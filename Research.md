# Research

This procedure governs the integration of new research material into the Open Machin repository. Follow the project [README](README.md), [physical source file conventions](Sources/README.md), and applicable copyright and database-rights controls throughout.

## Research runs and GitHub issues

Track every research run as a separate GitHub issue in the Open Machin repository. Open the research issue before starting work, or use the issue already opened for that run. Record the research material, scope and objectives in it.

Use the research issue to track progress, validation results, proposed changes, approval and the final outcome. Evidence conflicts and uncertain source matches are separate issues under section 5; link them to the research issue rather than treating them as separate research runs.

Prepare all workbook and reference-register changes as working changes until they have been validated and expressly approved under section 6. Opening a research issue or authorising research does not constitute approval to commit its results.

This workflow defines a single research run. Allocation of identifiers, coordination of overlapping workbook changes and merge handling for concurrent research runs are not yet specified.

## 1. Register the research material

- The authoritative research reference register is [references.xlsx](references.xlsx), worksheet `References`. It contains one row per distinct research source, with columns for reference ID, publication or evidence, edition / issue / date, author / publisher and notes.
- Before assigning a reference ID, consult the current workbook and establish whether the research source is already registered. Compare the identity of the publication, edition, issue or specimen, not just its filename or file format.
- If the research source is already registered, reuse its existing `Ref-nn`. Do not create another reference for that source. Supplement the existing row with additional evidenced identifying information where useful.
- If the research source is not registered, add a row with a unique reference ID of the form `Ref-nn` (for example, `Ref-01`) and sufficient bibliographic or identifying information to locate the evidence. Preserve existing reference IDs. If the identity of the source cannot be established, leave it unresolved rather than assigning a potentially duplicate reference.
- Update the working copy of `references.xlsx` as research proceeds, registering new evidence before using its ID in source-record provenance. Do not defer additions until the end of the research task. A reference entry does not indicate that the material is cleared for reuse.
- Keep original research material, including publications, scans, PDFs and OCR extracts, outside the repository.

## 2. Identify the relevant XLSX files

- Review the entire research input, including all pages, lists, tables, notices and footnotes. Extract all relevant evidenced facts about physical sources within the scope of Open Machin, regardless of when those sources were issued. Do not restrict extraction to new issues or to the month or year of publication of the research material.
- Consult the current physical-source records in the repository before making changes.
- Identify all relevant XLSX files according to the directory structure and file conventions in [Sources/README.md](Sources/README.md). Use the first-issue year of the physical source when determining the sheet workbook, not the date of the publication describing it. A single publication may therefore update several workbooks covering different years and source categories.
- Create a new XLSX file only where required for the new research and in accordance with the established conventions. Do not create empty workbooks.
- Use the exact StampCat DSL field names as physical-source XLSX column names, except for the `Provenance` research metadata field described in section 4. Where aliases exist, use the shortest valid DSL name or alias. Consult the current DSL; do not invent column names.
- Enter field values in the formats and using the permitted values defined by the current StampCat DSL. Do not invent values or alternative formats.
- Where a required workbook convention or source ID format has not yet been defined, do not invent one. Report the affected work as blocked.

## 3. Integrate the research findings

A physical source is the production object or form from which stamps originate, not the research material describing it. Distinguish sheets, booklets, panes and coils when reconciling evidence. A booklet contains one or more panes; a sheet contains stamps and does not contain panes.

### Source reconciliation

Begin with the following minimum set of attributes for determining whether different research references describe the same physical source:

| Source type | Primary matching attributes |
| --- | --- |
| Sheet | Stamp denomination, issue date, printing process (e.g. photogravure or lithography). |
| Booklet | Booklet face value and issue date. |
| Pane | Total face value of the pane and configuration of its stamps (denominations, quantities and relative positions). |
| Coil | Issue date and configuration of its stamps (denominations and repeating sequence). |

Compare values, printing processes and configurations exactly when known. Treat issue dates as approximate for matching purposes: different references may give slightly different dates for the same source, but dates years apart are not compatible for primary matching. No fixed date tolerance is prescribed. A date match for identification does not establish which reported date is correct. Do not use sheet configuration as a primary matching attribute. Printer identity may provide useful corroboration for sheets.

1. Consult the current repository records for sources of the same type, currency and reign, including potentially relevant adjacent issue years where dates differ.
2. Compare the primary matching attributes. If the evidence supports a unique, unambiguous match, associate the new evidence with the existing source ID and integrate the findings as described below.
3. If more than one candidate remains, consult additional evidenced distinguishing attributes only as needed to establish identity.
4. If no matching source exists, create a new record only when the evidence establishes that it is a distinct physical source.
5. If the identity remains ambiguous, or evidence conflicts, raise a GitHub issue under section 5. Do not merge uncertain matches, create potentially duplicate records or assume missing attributes.

These are initial reconciliation criteria, not a definition of source identity or an immutable composite key. Refine them only when actual research demonstrates that they are insufficient. Source reconciliation is distinct from identifying individual stamp varieties. This procedure does not prescribe a new workbook layout or DSL schema for panes; follow section 2 where conventions are not yet defined.

### Integration actions

| Finding | Action |
| --- | --- |
| Previously undocumented physical source | Add a new physical-source record with a unique, immutable source ID. |
| Information for an unpopulated field in an existing record | Populate the field. |
| Information confirms existing data | Retain the existing data and supplement its provenance. |
| Information conflicts with existing data | Retain the existing data unchanged and raise a GitHub issue as described in section 5. |
| Source identity is ambiguous or distinctness cannot be established | Leave the match unresolved and raise a GitHub issue as described in section 5. |
| Information is absent or inconclusive | Do not guess or populate unsupported values. |
| Research material omits an existing source | Do not delete the existing record. |

Preserve existing source IDs. Do not create a duplicate physical-source record where the evidence relates to an existing source. If the identity of a source cannot be established, leave the uncertain finding unresolved.

## 4. Record provenance

Maintain the single free-text `Provenance` field of each physical-source record in the XLSX workbooks. This is Open Machin research metadata and is currently an exception to the requirement that XLSX column names correspond to StampCat DSL fields. StampCat ingestion of this field is tracked separately in [StampCat issue #90](https://github.com/TS200010/StampCat/issues/90).

- On initial creation of a source record, record the evidence reference ID in the form `Ref-nn`. There is no requirement to identify individual fields.
- For subsequent field additions or amendments, record provenance in the form `<Ref-nn><Field>`, where `Field` identifies the affected field.
- Where new evidence corroborates an existing record, supplement its provenance; identify the relevant field if the corroboration is specific to that field.
- Preserve all previous provenance entries. Include page numbers or other evidence locators where necessary.

## 5. Report evidence conflicts and uncertain source matches

Raise a GitHub issue in the Open Machin repository whenever:

- References give conflicting information about an apparently identical physical source.
- A reference cannot be unambiguously associated with an existing physical source.
- The available evidence is insufficient to determine whether two physical sources are distinct.

Include in the issue:

- Source type, XLSX file path, physical source ID or candidate source IDs, and affected fields, where applicable.
- The current recorded values and provenance, where applicable.
- The conflicting or ambiguous information, including the relevant evidence reference IDs (`Ref-nn`) and page numbers or other locators where available.
- The primary matching attributes and any additional evidence relevant to an uncertain source match.
- Any proposed resolution, supporting evidence and remaining uncertainty. Do not propose a resolution as established fact unless supported by evidence.

Check for an existing issue covering the same conflict or ambiguity before creating a new one; add new evidence to that issue if appropriate. Link each relevant conflict or ambiguity issue to the current research run's issue. Preserve the existing data unchanged where it is disputed, leave uncertain source matches unresolved, and continue integrating unaffected findings.

Amend disputed data or reconcile uncertain sources only after the issue has been resolved and the change authorised. Preserve source IDs and provenance in accordance with section 4. Record the resolution in the issue, link the relevant commit if changes were required, and close the issue once resolved. The issue and its history provide a permanent record of the research decision.

## 6. Validate, approve and commit the research changes

### Validate

Before requesting approval, the research agent must check that:

- The source workbooks conform to the agreed directory, column, field-value and source-identity conventions, including the research-metadata exception in section 4.
- No duplicate active source IDs or duplicate reference IDs have been introduced.
- Every provenance reference resolves to an entry in the updated reference register.
- Existing source IDs and provenance have been preserved and no data has been inadvertently overwritten or deleted.
- The proposed changes are supported by the registered evidence and comply with the project's rights controls.
- Evidence conflicts and uncertain matches have corresponding GitHub issues linked to the research run, and disputed data has not been changed without an authorised resolution.

An automated XLSX validator within Open Machin is a future development task. Until one is available, carry out these checks explicitly and report their results; do not assume that validation has passed.

### Submit for approval

Post the research summary to the research issue and make the proposed workbook changes available for review without committing them. Include:

- Evidence reviewed and reference IDs added or reused.
- Files to be added or changed.
- Source records added, existing records supplemented or amended, and the nature of those changes.
- Validation results and any outstanding checks.
- Linked issues for conflicts and ambiguities, and research findings deferred or unresolved.

Complete all required validation before seeking approval. Await explicit approval of the proposed changes from the project owner or an authorised reviewer. The research agent must not approve its own changes, treat silence as approval or infer approval from permission to start the research. Record the approval in the research issue. If the proposed changes are revised after approval, validate the revised changes and obtain approval again before committing.

### Commit and close

Only after approval:

1. Commit the approved source workbooks and the updated `references.xlsx`, where changed, together in a single research commit so the repository remains internally consistent. Reference the research issue number and summarise the changes in the commit message.
2. Record the resulting commit ID and final outcome in the research issue.
3. Close the research issue once the approved work has been committed and the outcome recorded. Separate evidence-conflict issues remain open until individually resolved.

If approval has not been given, leave the research issue open and the proposed changes uncommitted. Do not commit research changes on the agent's own authority.

The repository is the authoritative location for the integrated research. StampCat consumes the consolidated physical-source data and does not reconcile conflicting historical evidence.
