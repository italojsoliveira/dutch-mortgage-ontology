# From an RDF knowledge graph to an annotated ODT

Goal: produce an `.odt` document in which the pieces of information extracted from the
original PDF are hyperlinks to URIs of your RDF knowledge graph. In a mortgage deed,
the term "Mortgagee" should link to the ontology class (e.g. FIBO's
[`fibo-loan-reln-mtg:Mortgagee`](https://spec.edmcouncil.org/fibo/ontology/LOAN/RealEstateLoans/Mortgages/Mortgagee))
and the bank's name should link to the individual (instance) URI of that bank in your graph.

All Python snippets below were tested with Python 3.14, `rdflib` 7.6, `odfdo` 3.24 and
`odfpy` 1.4.1.

---

## 1. The big picture

**How hyperlinks work in ODT.** An `.odt` file is a ZIP package; the text lives in
`content.xml`. A hyperlink is simply:

```xml
<text:p>... the <text:a xlink:href="https://example.org/id/acme-bank">Acme Bank plc</text:a> ...</text:p>
```

`xlink:href` accepts any IRI, so ontology and instance URIs work as-is. In
LibreOffice/Collabora the reader follows a link with Ctrl+Click.

**Two annotation layers.** You can annotate at two levels; they are independent:

1. **Visible hyperlinks** (`text:a`) — what you asked for. Human-clickable, survives
   conversion to PDF/HTML/DOCX.
2. **Embedded RDF metadata** — ODF 1.2 has *native* RDF support: RDF/XML files inside
   the package plus RDFa-style in-content annotations. Machine-readable, invisible to
   the reader. Optional; see section 6.

**Pipeline:**

```
RDF graph (.ttl)  --rdflib-->  {label -> URI} map
                                     |
document text (PDF / new)  -->  plain .odt  --odfdo-->  annotated .odt (text:a links)
                                                            + optionally embedded RDF
```

---

## 2. Toolchain

```bash
pip install rdflib odfdo odfpy
```

| Tool | Role |
|---|---|
| [rdflib](https://rdflib.readthedocs.io/) | Load the graph, query labels/URIs (SPARQL or triple patterns) |
| [odfdo](https://github.com/jdum/odfdo) | Actively maintained ODF library; `Paragraph.set_link(url, regex=...)` is ideal for annotating existing text |
| [odfpy](https://github.com/eea/odfpy) | Lower-level classic library; good for generating documents element by element |
| LibreOffice (headless) | Optional: PDF → ODT conversion, ODT → PDF export |
| [pandoc](https://pandoc.org/MANUAL.html) | Optional: Markdown/HTML → ODT (links included) |
| [spaCy](https://spacy.io/usage/rule-based-matching) | Optional: smarter entity-mention matching |

---

## 3. Step 1 — Build a `label → URI` map from the graph

Running example, `deed.ttl`:

```turtle
@prefix ex:       <https://example.org/id/> .
@prefix fibo-mtg: <https://spec.edmcouncil.org/fibo/ontology/LOAN/RealEstateLoans/Mortgages/> .
@prefix rdfs:     <http://www.w3.org/2000/01/rdf-schema#> .

fibo-mtg:Mortgagee rdfs:label "Mortgagee" .

ex:acme-bank a fibo-mtg:Mortgagee ;
    rdfs:label "Acme Bank plc" .

ex:john-doe rdfs:label "John Doe" .
```

Collect every human-readable name together with its URI:

```python
from rdflib import Graph
from rdflib.namespace import RDFS, SKOS, FOAF

g = Graph()
g.parse("deed.ttl")        # instance data extracted from the PDF
# g.parse("ontology.ttl")  # also load the ontology if class labels live there

LABEL_PROPS = [RDFS.label, SKOS.prefLabel, SKOS.altLabel, FOAF.name]

label_to_uri: dict[str, str] = {}
for prop in LABEL_PROPS:
    for subject, label in g.subject_objects(prop):
        if getattr(label, "language", None) in (None, "en"):   # pick your language
            label_to_uri[str(label)] = str(subject)
```

Equivalent SPARQL, if you prefer:

```python
rows = g.query("""
    PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
    PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
    SELECT ?entity ?label WHERE {
        ?entity rdfs:label|skos:prefLabel|skos:altLabel ?label .
    }
""")
label_to_uri = {str(row.label): str(row.entity) for row in rows}
```

Practical notes:

- Make sure **ontology terms** ("Mortgagee", "Mortgage Deed", ...) and **individuals**
  ("Acme Bank plc", "John Doe", ...) both end up in the map — load the ontology file
  into the same `Graph` if its labels aren't in your extraction output.
- Add spelling variants as `skos:altLabel` in the graph rather than hard-coding them in
  the annotation script — the graph stays the single source of truth.

---

## 4. Step 2 — Get the deed text into an ODT

Pick whichever matches your situation:

- **A. You still have the PDF and want its text as ODT.** Convert with LibreOffice:

  ```bash
  soffice --headless --infilter="writer_pdf_import" --convert-to odt deed.pdf
  ```

  Caveat: PDF import is layout-oriented; you often get one paragraph per printed line,
  hyphenated words split in two, etc. If matching fails later, extract clean text with
  [PyMuPDF](https://pymupdf.readthedocs.io/) or `pdfplumber` first, reflow it into real
  paragraphs, and generate the ODT yourself (route B).

- **B. You generate the document from the graph.** Build paragraphs programmatically
  (section 5, option 2) — typical when the ODT is a report/summary of the extracted data
  rather than a facsimile of the deed.

- **C. You author the text in Markdown.** Put links inline and let pandoc produce the ODT:

  ```markdown
  THIS DEED is made between the [Mortgagee](https://spec.edmcouncil.org/fibo/ontology/LOAN/RealEstateLoans/Mortgages/Mortgagee),
  [Acme Bank plc](https://example.org/id/acme-bank), and the Mortgagor.
  ```

  ```bash
  pandoc deed.md -o deed.odt
  ```

---

## 5. Step 3 — Insert the hyperlinks

### Option 1 (recommended): annotate an existing ODT with odfdo

`odfdo` can wrap any regex match inside a paragraph in a `text:a` element, even when the
paragraph already contains spans/styles:

```python
import re

from odfdo import Document
from rdflib import Graph
from rdflib.namespace import RDFS

g = Graph()
g.parse("deed.ttl")
label_to_uri = {str(label): str(entity)
                for entity, label in g.subject_objects(RDFS.label)}

doc = Document("deed.odt")
targets = list(doc.body.paragraphs) + list(doc.body.headers)

# Longest labels first, so "Acme Bank plc" is linked before a shorter
# overlapping label (e.g. "Acme") could grab part of it.
for label, uri in sorted(label_to_uri.items(), key=lambda kv: len(kv[0]), reverse=True):
    pattern = r"\b" + re.escape(label) + r"\b"
    for paragraph in targets:
        if re.search(pattern, str(paragraph)):
            paragraph.set_link(url=uri, regex=pattern)

doc.save("deed-annotated.odt")
```

Resulting `content.xml` (verified output):

```xml
<text:p>THIS MORTGAGE DEED is made between the
  <text:a xlink:href="https://spec.edmcouncil.org/fibo/ontology/LOAN/RealEstateLoans/Mortgages/Mortgagee">Mortgagee</text:a>,
  <text:a xlink:href="https://example.org/id/acme-bank">Acme Bank plc</text:a>,
  and the Mortgagor, <text:a xlink:href="https://example.org/id/john-doe">John Doe</text:a>.</text:p>
```

Notes:

- `set_link(url, regex=...)` links **every** occurrence in the paragraph. To link only a
  specific one, use `set_link(url, offset=..., length=...)` with offsets from
  `re.finditer` over `str(paragraph)`.
- Prepend `(?i)` to the pattern for case-insensitive matching; keep the `\b` word
  boundaries so "Mortgagee" never matches inside "Mortgagees" unintentionally (add
  explicit inflected patterns like `r"\bMortgagees?\b"` when you do want them).
- Nested links are invalid ODF. The longest-first ordering avoids most collisions, but if
  one label is a substring of another (e.g. "Bank" and "Acme Bank plc"), consider
  dropping the generic label or checking `paragraph.get_links()` before linking.
- Quick inspection of the result:

  ```bash
  unzip -p deed-annotated.odt content.xml | grep -o '<text:a[^>]*>'
  ```

### Option 2: generate the ODT from scratch with odfpy

Use this when building the document programmatically. The `Internet Link` character
style makes links render blue/underlined as readers expect:

```python
from odf.opendocument import OpenDocumentText
from odf.style import Style, TextProperties
from odf.text import A, H, P

doc = OpenDocumentText()

link_style = Style(name="Internet_20_Link", displayname="Internet Link", family="text")
link_style.addElement(
    TextProperties(color="#0563c1", textunderlinestyle="solid", textunderlinewidth="auto")
)
doc.styles.addElement(link_style)

doc.text.addElement(H(outlinelevel=1, text="Mortgage Deed"))

p = P(text="THIS DEED is made between the ")
p.addElement(A(type="simple",
               href="https://spec.edmcouncil.org/fibo/ontology/LOAN/RealEstateLoans/Mortgages/Mortgagee",
               text="Mortgagee", stylename=link_style, visitedstylename=link_style))
p.addText(", ")
p.addElement(A(type="simple", href="https://example.org/id/acme-bank",
               text="Acme Bank plc", stylename=link_style, visitedstylename=link_style))
p.addText(", and the Mortgagor.")
doc.text.addElement(p)

doc.save("deed.odt")
```

(`odfdo` can generate documents too — `Paragraph`, `Header`, `Link` classes — if you
prefer a single library for both generating and annotating.)

### Option 3: Markdown + pandoc

If you generate the text anyway, emitting Markdown with inline links (section 4, route C)
and converting with pandoc is the least code. Trade-off: no access to ODF-specific
features like embedded RDF metadata.

---

## 6. Optional Step 4 — Embed machine-readable RDF in the ODT

Hyperlinks are for humans. If downstream tools should be able to *query* the annotations,
use ODF 1.2's native RDF metadata (ODF 1.2 Part 1, §4.2; Part 3, §3.6 and ch. 6):

- The package may contain any number of **RDF/XML metadata files**; all of them must be
  listed in a **`manifest.rdf`** file at the package root, using the
  `http://docs.oasis-open.org/ns/office/1.2/meta/pkg#` vocabulary:

  ```xml
  <?xml version="1.0" encoding="UTF-8"?>
  <rdf:RDF xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#"
           xmlns:pkg="http://docs.oasis-open.org/ns/office/1.2/meta/pkg#">
    <pkg:Document rdf:about="">
      <pkg:hasPart rdf:resource="metadata/deed.rdf"/>
    </pkg:Document>
    <pkg:MetadataFile rdf:about="metadata/deed.rdf"/>
  </rdf:RDF>
  ```

  Simplest useful variant: serialize your whole graph as RDF/XML
  (`g.serialize(destination="deed.rdf", format="xml")` — Turtle is not allowed here),
  add it to the `.odt` with Python's `zipfile`, and write the `manifest.rdf` above.
  The knowledge graph then travels inside the document.

- **In-content metadata (RDFa subset).** Elements such as `text:p`, `text:h`,
  `text:span`... accept `xhtml:about`, `xhtml:property`, `xhtml:content`,
  `xhtml:datatype` and `xml:id`; the inline element `text:meta` marks an arbitrary text
  range. This lets you state *in the content itself* that a text range denotes a graph
  resource:

  ```xml
  <text:meta xml:id="anno1"
             xhtml:about="https://example.org/id/acme-bank"
             xhtml:property="rdfs:label">Acme Bank plc</text:meta>
  ```

  (`xhtml:property` takes a CURIE; its prefix must be bound to an XML namespace, see
  Part 1 §4.2.1. Files containing in-content metadata must also be listed in
  `manifest.rdf`.)

- **LibreOffice API.** LibreOffice implements all of this through the `com.sun.star.rdf`
  UNO interfaces — `XDocumentMetadataAccess` (manage graphs/manifest), `XMetadatable`
  (give an element a stable URI), and the `com.sun.star.text.InContentMetadata` service
  (annotate a text range). Scriptable from Python via `python-uno`. See the
  [RDF metadata developer guide](https://wiki.openoffice.org/wiki/Documentation/DevGuide/OfficeDev/RDF_metadata).

When to bother: round-tripping annotations, semantic search over document collections,
or feeding the ODT back into an RDF pipeline. If nobody will consume the embedded RDF,
the hyperlinks from section 5 are enough.

---

## 7. Entity-matching tips (the fiddly part)

- **Longest label first**, always — prevents partial matches inside longer names.
- **Word boundaries** (`\b`) and careful case handling: case-insensitive matching helps
  with "mortgagee" vs "Mortgagee", but generic words ("Bank", "Deed") then over-match;
  prefer precise labels and `skos:altLabel` variants over loosening the regex.
- **Ambiguity**: two entities sharing a label ("John Doe" the mortgagor vs a witness)
  cannot be resolved by string matching. Options: disambiguate in the graph (longer
  labels), link only within known sections, or match with context using spaCy's
  `PhraseMatcher` and a small ruleset.
- **Provenance offsets beat re-matching.** If your extraction pipeline recorded *where*
  each fact came from — e.g. [NIF](https://persistence.uni-leipzig.org/nlp2rdf/)
  `nif:beginIndex`/`nif:endIndex` or a
  [W3C Web Annotation](https://www.w3.org/TR/annotation-model/)
  `oa:TextPositionSelector` — use those character offsets directly with
  `set_link(url, offset=..., length=...)` instead of regexes. Consider storing such
  offsets in the graph now if you control the extractor.
- **Link all occurrences or only the first?** Legal documents often define a term once
  ("hereinafter the 'Mortgagee'"); linking every occurrence is noisy. First-occurrence-only
  is easy: stop after the first successful `set_link` per label.

---

## 8. Gotchas checklist

- **Make the URIs worth clicking.** A link to a URI that returns nothing frustrates
  readers. Use dereferenceable URIs: a persistent-identifier service like
  [w3id.org](https://w3id.org/) or purl.org in front of your namespace, and a Linked-Data
  front end (LodView, Trifid, or a simple per-entity HTML page) over your triple store.
  Ontology URIs like FIBO's already resolve to documentation pages.
- **PDF→ODT conversion fragments text** (line-per-paragraph, hyphenation). Regexes fail
  across paragraph boundaries — clean the text first (section 4A).
- **No nested `text:a` elements** — invalid ODF; see the ordering advice in section 5.
- **Verify the output**: open in LibreOffice (links should Ctrl+Click through), or dump
  `content.xml` (`unzip -p file.odt content.xml`), or list links programmatically with
  `Document("file.odt").body.get_links()`.
- **Keep graph and document in sync** by regenerating the ODT from the graph rather than
  hand-editing the result.
- Need a PDF at the end again? `soffice --headless --convert-to pdf deed-annotated.odt`
  preserves the hyperlinks.

---

## 9. Resources

**Libraries**

- rdflib documentation — https://rdflib.readthedocs.io/
- odfdo (GitHub) — https://github.com/jdum/odfdo — and its ~60 runnable recipes:
  https://jdum.github.io/odfdo/recipes.html
- odfpy (GitHub, includes wiki examples) — https://github.com/eea/odfpy
- PyMuPDF (PDF text extraction) — https://pymupdf.readthedocs.io/
- spaCy rule-based matching — https://spacy.io/usage/rule-based-matching
- pandoc manual — https://pandoc.org/MANUAL.html
- Java stack alternative: Apache Jena (https://jena.apache.org/) + ODF Toolkit
  (https://odftoolkit.org/)

**ODF specification & semantic metadata**

- ODF 1.2 Part 1, §4.2 "RDF Metadata" (incl. in-content RDFa) —
  https://docs.oasis-open.org/office/v1.2/os/OpenDocument-v1.2-os-part1.html
- ODF 1.2 Part 3 "Packages", §3.6 metadata files & ch. 6 manifest ontology —
  https://docs.oasis-open.org/office/v1.2/os/OpenDocument-v1.2-os-part3.html
- RDF metadata in OpenOffice/LibreOffice (developer guide, `com.sun.star.rdf`) —
  https://wiki.openoffice.org/wiki/Documentation/DevGuide/OfficeDev/RDF_metadata
- LibreOffice UNO API reference (rdf module) — https://api.libreoffice.org/docs/idl/ref/
- LibreOffice command-line parameters (headless conversion) —
  https://help.libreoffice.org/latest/en-US/text/shared/guide/start_parameters.html

**Vocabularies & URI infrastructure**

- FIBO Loans domain (mortgage terminology, e.g. the `Mortgagee` class) —
  https://spec.edmcouncil.org/fibo/ontology/LOAN/RealEstateLoans/Mortgages/Mortgagee
- SKOS (labels/synonyms) — https://www.w3.org/TR/skos-reference/
- SPARQL 1.1 query language — https://www.w3.org/TR/sparql11-query/
- W3C Web Annotation Data Model (text anchors/selectors) — https://www.w3.org/TR/annotation-model/
- NIF – NLP Interchange Format (text offsets in RDF) — https://persistence.uni-leipzig.org/nlp2rdf/
- w3id.org persistent identifiers — https://w3id.org/
