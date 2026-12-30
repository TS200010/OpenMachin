# Physical source files

This document defines the organisation of the authoritative Open Machin physical-source data. It applies to research and updates to the XLSX files.

## Directory structure

```text
Sources/
├── README.md
├── LSD/
│   ├── Sheets/
│   │   └── [Year].xlsx
│   ├── Booklets/
│   │   └── [Bookmark type].xlsx
│   └── Coils.xlsx
├── DecimalQE/
│   ├── Sheets/
│   │   └── [Year].xlsx
│   ├── Booklets/
│   │   └── [Bookmark type].xlsx
│   └── Coils.xlsx
└── DecimalKC/
    ├── Sheets/
    │   └── [Year].xlsx
    ├── Booklets/
    │   └── [Bookmark type].xlsx
    └── Coils.xlsx
```

The three top-level data categories are pre-decimal (LSD), decimal Queen Elizabeth II and decimal King Charles III. Non-value indicators belong in the relevant decimal reign category.

- **Sheets:** one XLSX file per year of first issue, named by the four-digit year (for example, `1971.xlsx`).
- **Booklets:** one XLSX file per booklet type, grouped by Bookmark Catalogue type where applicable. This is an organisational convention only, not the Open Machin data model or a source numbering system. Use independently expressed file names and respect the project's rights controls; do not reproduce proprietary codes or catalogue records. The precise filenames and handling of types not covered by Bookmark are to be established before files are created.
- **Coils:** a single `Coils.xlsx` in each applicable currency/reign category. No finer subdivision is required at present.

Directories and workbooks are created as needed. Do not create empty workbooks or placeholder data records.

## XLSX column names and field values

The column names in physical-source XLSX workbooks must match the field names defined by the StampCat DSL exactly. Where a DSL field has aliases, use the shortest valid DSL name or alias for the column. Do not invent alternative names or use multiple columns for aliases of the same field. Consult the current StampCat DSL before defining column names.

Field values in physical-source XLSX workbooks must conform to the permitted values and corresponding value formats defined by the current StampCat DSL. Do not invent values or alternative formats.

## Physical source identity

Each source record represents a uniquely identified physical production source (a sheet, booklet or coil), not a publication describing it. Its source ID is assigned once and is immutable.

The hierarchy and workbooks are organisational groupings, not part of the identifier. Moving a record to another workbook or directory must not change its ID. Corrections to a record must retain its ID. New physical sources receive new IDs; the precise identifier format is a separate design decision.

Maintain only one active record for each physical source ID. Changes must be made incrementally and preserve the association with the source ID. Do not silently remove records merely because a publication omits them. The detailed incremental update and deletion protocol is to be specified separately.

## Provenance

Each physical source record has a single free-text `Provenance` field. Record concise references to the publications or other evidence used, with edition, page or other locators where useful. The common publication register is [references.xlsx](../references.xlsx).

Ordinary provenance is at source-record level. Name individual attributes in the field only where it is necessary to clarify which evidence supports a particular fact, discrepancy, correction or uncertainty. There is no separate provenance table or requirement to annotate every attribute individually.

Provenance provides an audit trail of independent compilation; it does not establish reuse rights by itself. Original evidence, including publications, scans, PDFs and OCR extracts, is retained outside this repository. The repository holds consolidated factual records and references, not copies of the underlying evidence.

## Research and compilation workflow

1. Consult the repository's current source records and identify the relevant physical sources.
2. Examine the new evidence in its available format; extract relevant objective facts and assess them against existing records under the project's research and rights controls.
3. Reconcile information from different publications before updating the authoritative XLSX files. Record significant disagreements, corrections and unresolved uncertainty in the source provenance. Do not guess missing information.
4. Add or amend the relevant source records, preserving existing identifiers and provenance. Register any new evidence references as necessary, and commit the changes to Git.
5. StampCat consumes the consolidated XLSX data and deterministically compiles the derived catalogue, including incremental source updates. StampCat does not perform historical research, resolve conflicting publications or interpret the provenance field.

The Open Machin repository, not conversation history or StampCat's derived records, is the persistent authoritative location for integrated research.
