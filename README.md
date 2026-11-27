# Metathon: From Metadata Guidelines to Practical Tools

**A joint hands-on workshop of NFDI4Cat and NFDI4ING**
Frankfurt, 8 December 2026 · 60 minutes · bring your laptop

In this workshop you take one piece of metadata all the way from a *template* to a *queryable knowledge graph*, using only your web browser:

```
 ① SHACL Editor        ② SHACL Form          ③ Demo-Repo4Cat        ④ SemMan4Cat
 extend a profile  ──▶  fill in a form   ──▶  upload the .ttl  ──▶  visualize + query
  (shape.ttl)          (metadata.ttl)         (dataset)              (SPARQL)
```

No installation is needed. Everything in this repository is meant to be opened, copied or downloaded during the session.

---

## Contents

- [Before the workshop](#before-the-workshop)
- [Agenda](#agenda)
- [Step 0 – Get the files](#step-0--get-the-files)
- [Step 1 – Extend a SHACL shape](#step-1--extend-a-shacl-shape-shacl-editor)
- [Step 2 – Create your metadata](#step-2--create-your-metadata-shacl-form)
- [Step 3 – Upload to Demo-Repo4Cat](#step-3--upload-to-demo-repo4cat)
- [Step 4 – Query in SemMan4Cat](#step-4--visualize-and-query-semman4cat)
- [Bonus track: CoreMeta4Cat](#bonus-track-coremeta4cat-catalysis)
- [Repository contents](#repository-contents)
- [Troubleshooting](#troubleshooting)
- [Glossary](#glossary)
- [Tools from both consortia](#tools-from-both-consortia)
- [Organizers](#organizers)

---

## Before the workshop

Please prepare this before you arrive. It saves about 10 minutes in the session.

- [ ] A laptop (Windows, macOS or Linux) with a current browser (Firefox, Chrome, Edge or Safari).
- [ ] **A Demo-Repo4Cat account.** Go to <https://demo-repository.nfdi4cat.org>, click **Sign Up** and create an account. This is a demo system: do not upload real or confidential data.
- [ ] This repository on your laptop: **Code → Download ZIP** on GitHub, then unzip it. (Or `git clone` it.)
- [ ] Optional: open the four tool links once to check they load on your network:
  - SHACL Editor: <https://ulb-darmstadt.github.io/shacl-graph-editor/#/editor>
  - SHACL Form: <https://ulb-darmstadt.github.io/shacl-form/#try-your-own>
  - Demo-Repo4Cat: <https://demo-repository.nfdi4cat.org>
  - SemMan4Cat: <https://semman4cat.nfdi4cat.org/public>

Prior knowledge of RDF or SHACL is helpful but not required. The introduction covers the basics, and the [glossary](#glossary) explains the terms.

## Agenda

| Time | Part | Tool |
|---|---|---|
| 5 min | Introduction: RDF, SHACL, ontologies, knowledge graphs, SPARQL |  |
| 10 min | [**Step 1:**](#step-1--extend-a-shacl-shape-shacl-editor) Add your own fields to a SHACL shape | SHACL Editor |
| 10 min | [**Step 2:**](#step-2--create-your-metadata-shacl-form) Create a metadata file from the shape | SHACL Form |
| 10 min | [**Step 3:**](#step-3--upload-to-demo-repo4cat) Upload the metadata to the demo repository | Demo-Repo4Cat |
| 10 min | [**Step 4:**](#step-4--visualize-and-query-semman4cat) Visualize and query everyone's data | SemMan4Cat |
| 15 min | Wrap-up, overview of NFDI4Cat and NFDI4ING tools, discussion | |

---

## Step 0 – Get the files

You need these files from this repository:

| File | Used in |
|---|---|
| [`shapes/Workshop_SHACL_Example.ttl`](shapes/Workshop_SHACL_Example.ttl) | Step 1 (reference solution) and Step 2 |
| [`examples/example_tool_metadata.ttl`](examples/example_tool_metadata.ttl) | Step 2/3 (what your result should look like) |
| [`queries/*.rq`](queries/) | Step 4 |

## Step 1 – Extend a SHACL shape (SHACL Editor)

**Goal:** Start from the *metadata4ing Tool* profile and add fields so it can describe a lab device or software tool, then export it as a `.ttl` file.

1. Open the **SHACL Editor**: <https://ulb-darmstadt.github.io/shacl-graph-editor/#/editor>
2. Choose **Load profiles from Metadata Profile Service** and search for the **metadata4ing (M4I) Tool** profile.
   This profile is the base and already contains fields such as name, description, serial number and manufacturer.
3. Create a new profile that builds on the Tool profile and add the following fields:

   | Field name | Property (path) | Value type | Max. count |
   |---|---|---|---|
   | has Developer | `https://w3id.org/i40/sto#hasDeveloper` | `xsd:Name` | 3 |
   | has Purpose | `https://w3id.org/dpv#hasPurpose` | `xsd:string` | 1 |
   | has Institution | `https://dblp.org/rdf/schema#affiliationInstitution` | a nested shape (see below) | – |

   The nested **Institution** shape gets two fields:

   | Field name | Property (path) | Value type | Max. count |
   |---|---|---|---|
   | hasROR | `http://w3id.org/nfdi4ing/metadata4ing#hasRorId` | `xsd:anyURI` | 1 |
   | has name | `https://w3id.org/dpv#hasName` | `xsd:string` | 1 |

4. Optional: add a field of your own that matters for *your* tools (for example a calibration date or a location).
5. **Export** the profile as Turtle and save it as `my_shape.ttl`.

> **Stuck or running out of time?** Use [`shapes/Workshop_SHACL_Example.ttl`](shapes/Workshop_SHACL_Example.ttl). It is the finished version of this step, and you can continue with Step 2 straight away.

## Step 2 – Create your metadata (SHACL Form)

**Goal:** Turn the shape into a web form, fill it in and get a valid RDF metadata file.

1. Open **SHACL Form**: <https://ulb-darmstadt.github.io/shacl-form/#try-your-own>
2. Open `my_shape.ttl` (or `shapes/Workshop_SHACL_Example.ttl`) in a text editor, copy the whole content and paste it into the box **"Enter your SHACL shapes here"**.
   A form is generated from the shape automatically.
3. Fill in the form for a real or invented tool, for example:
   - Name: *Testing tool MK2*
   - Description: *Tool for testing catalyst concentration in a flow reactor*
   - Developer(s): your name
   - Purpose: what the tool is used for
   - Institution: name and ROR ID of your institution (look it up at <https://ror.org>, e.g. `https://ror.org/01k97gp34` for TU Dortmund)
4. The RDF appears in the box **"Output generated by the form"** while you type. Copy it into a new text file and save it as `<yourname>_tool.ttl`.
   Compare it with [`examples/example_tool_metadata.ttl`](examples/example_tool_metadata.ttl). It should look similar.

> **Tip:** Red markers in the form show validation errors from the shape (for example a value that is not a valid URI). This is SHACL validation at work.

## Step 3 – Upload to Demo-Repo4Cat

**Goal:** Store your metadata file in a (demo) research data repository so it becomes findable by other services.

1. Log in at **Demo-Repo4Cat**: <https://demo-repository.nfdi4cat.org> (Dataverse software).
2. Open the collection named by the workshop team. If none is named, use **Single publications [demo]**.
3. Click **Add Data → New Dataset** and fill in the required citation metadata (title, author, contact, description, subject).
   Tip: include `Metathon` in the title so your dataset is easy to find.
4. Upload your `<yourname>_tool.ttl` file under **Files** and click **Save Dataset**.
5. Click **Publish Dataset** so that SemMan4Cat can read it. This is a demo instance: published datasets get only demo identifiers, not real DOIs.

## Step 4 – Visualize and query (SemMan4Cat)

**Goal:** Explore the uploaded metadata as a graph and answer questions about it with SPARQL.

1. Open **SemMan4Cat**: <https://semman4cat.nfdi4cat.org/public>
2. Click **Update from Repo4Cat** so that newly published files are loaded. Your file should appear in the list with the name of your dataset.
3. Click **Visualize** next to your file to see your metadata as a graph. Find your tool, its developers and the institution node.
4. Click **Query** and run the prepared SPARQL queries from the [`queries/`](queries/) folder (copy and paste):

   | Query | Question it answers |
   |---|---|
   | [`01_tools_overview.rq`](queries/01_tools_overview.rq) | Which tools are described, by whom, for what and where? |
   | [`02_tools_per_institution.rq`](queries/02_tools_per_institution.rq) | How many tools does each institution contribute? |
   | [`03_developers.rq`](queries/03_developers.rq) | Who developed which tool? |
   | [`04_all_triples.rq`](queries/04_all_triples.rq) | What is in this file at all? (raw triples) |
   | [`05_coremeta4cat_experiments.rq`](queries/05_coremeta4cat_experiments.rq) | Bonus track: catalytic reaction experiments |

5. Try changing a query: add a `FILTER(CONTAINS(LCASE(?purpose), "catalyst"))` line inside the `WHERE { … }` block of query 01, or query another participant's file.

---

## Bonus track: CoreMeta4Cat (catalysis)

If you are done early or come from catalysis, repeat Steps 2–4 with [`shapes/CoreMeta4Cat-based_shape.ttl`](shapes/CoreMeta4Cat-based_shape.ttl).
It is a simplified demo profile inspired by the CoreMeta4Cat application profile for catalytic reaction experiments. It describes the catalyst, the reaction (with Voc4Cat terms) and the reaction conditions as linked, nested shapes.
Query the result with [`05_coremeta4cat_experiments.rq`](queries/05_coremeta4cat_experiments.rq).

---

## Repository contents

```
.
├── README.md                              this guide
├── shapes/
│   ├── Workshop_SHACL_Example.ttl         Step 1 solution: M4I Tool profile + developer, purpose, institution
│   └── CoreMeta4Cat-based_shape.ttl       bonus: catalytic reaction experiment profile
├── examples/
│   └── example_tool_metadata.ttl          example output of Step 2 (a tool described with the shape above)
└── queries/
    ├── 01_tools_overview.rq
    ├── 02_tools_per_institution.rq
    ├── 03_developers.rq
    ├── 04_all_triples.rq
    └── 05_coremeta4cat_experiments.rq
```

## Troubleshooting

| Problem | What to do |
|---|---|
| SHACL Form shows no form after pasting | Check that you pasted the *whole* file, including all `@prefix` lines at the top. |
| The form misses the base Tool fields (name, description …) | The shape imports the M4I Tool profile from the web (`owl:imports`). Check your internet connection and reload. |
| I lost my form input | SHACL Form does not save anything. Copy the output into a file as soon as you are done. |
| I cannot log in to Demo-Repo4Cat | Use **Sign Up** first. If the account does not work, ask a workshop team member. |
| My file does not appear in SemMan4Cat | The dataset must be **published**, the file must end in `.ttl`, and someone must click **Update from Repo4Cat**. |
| A query returns no rows | Check that you query the right file, and run `04_all_triples.rq` to see which properties your file actually uses. |
| Nothing works on the conference Wi-Fi | Pair up with a neighbour, or follow along on the projector. All steps are also shown live. |

## Glossary

| Term | Meaning |
|---|---|
| **RDF** | Resource Description Framework: describes data as *subject – predicate – object* triples that link into a graph. |
| **TTL / Turtle** | A human-readable text format for RDF (`.ttl` files). |
| **Ontology** | A formal, shared definition of the concepts and relations of a domain (e.g. metadata4ing, Voc4Cat). |
| **Knowledge graph** | A network of linked data, here built from everyone's uploaded metadata. |
| **SHACL** | Shapes Constraint Language: describes which properties a resource must or may have and which values are allowed. Used here as a metadata *template* and for *validation*. |
| **Shape / profile** | A SHACL description of one kind of thing (e.g. "a tool"). A profile can combine several shapes. |
| **SPARQL** | The query language for RDF: like SQL, but for graphs. Variables start with `?`. |
| **FAIR** | Findable, Accessible, Interoperable, Reusable: the principles behind all of this. |
| **RDM** | Research data management. |
| **ROR** | Research Organization Registry: persistent IDs for institutions (<https://ror.org>). |

## Tools from both consortia

The workshop uses four tools. These are the related services from both consortia that are discussed in the wrap-up:

**NFDI4Cat**
- Voc4Cat: vocabulary for catalysis
- Meta4Cat, CoreMeta4Cat, DCAT-AP+: metadata profiles and standards for catalysis
- Repo4Cat: research data repository (<https://repository.nfdi4cat.org>, demo instance used today)
- SemMan4Cat: semantic data management, visualization and SPARQL on Repo4Cat data
- Vis4Cat, KGLit4Cat

**NFDI4ING**
- metadata4ing (M4I): ontology for engineering research processes
- Metadata Profile Service (MPS): search, create and share SHACL profiles (used in Coscine). The SHACL Editor used today is a development version of its new frontend.
- SHACL Form: web component that turns SHACL shapes into forms (used in Coscine, MPS, KGE)
- Knowledge Graph Explorer (KGE): explore, filter and search RDF data
- Terminology Service (used in RADAR4ING)
- Verification & Validation platform with Snakemake exporter plugin

## Organizers

- Alexander Sommer-Behr (TU Dortmund), moderator for NFDI4Cat
- Marc Völkenrath (TU Dortmund)
- Arjun Neyyathala (Karlsruhe Institute of Technology)
- Nadiia Huskova, Yuliia Dikova (University of Stuttgart, HLRS)
- Michael Liebau (Leipzig University)
- Mohammad Khatamirad (TU Berlin)
- Marc Fuhrmans, Dominik Demuth (TU Darmstadt, ULB)
- Dorothea Iglezakis (University of Stuttgart, UB)
- Felix Engel (TIB Hannover)
