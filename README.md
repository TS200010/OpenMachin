# Open Machin

## Purpose

Open Machin aims to create a comprehensive database of the physical sources of British Machin definitive stamps, from which the characteristics of individual stamps can be derived.

The objective is to enable a collector presented with an individual Machin stamp to establish what that stamp represents and, by progressively narrowing the possibilities, identify the physical source or sources from which it could have originated.

The ambition is to make the full complexity of Machin stamp collecting accessible without requiring the collector to acquire an extensive knowledge of the series before being able to identify a stamp.

## The problem

A collector confronted with a box of Machin stamps faces a surprisingly difficult identification problem. Existing catalogues contain a wealth of information, but navigating them requires an understanding of the possible varieties, their distinguishing characteristics and the way each catalogue organises them.

The collector may need to consult several catalogues before being confident that all the possibilities have been considered.

Open Machin approaches the problem from the opposite direction: starting with the stamp in front of the collector, rather than a catalogue entry.

## Physical sources and observable differences

**Catalogue the physical sources. Derive the stamps.**

The foundation of Open Machin is an inventory of the physical production objects or evidenced production forms from which Machin stamps originate. The initial hierarchy is:

- Sheets
- Booklets
- Coils

The source files are organised first by currency and reign (LSD, DecimalQE and DecimalKC), then by physical source category. The DecimalKC category includes the successor King Charles III definitives. Booklet panes and other production detail belong in the physical-source data model. The workbook organisation is not the source identity or the derived stamp classification; see [Physical source file conventions](Sources/README.md).

The primary records will describe the physical sources themselves: their construction, arrangement, intended production characteristics and, where relevant, the characteristics of stamp positions within them. Observable characteristics are attributes of these sources or their constituent positions, rather than the basis for an externally imposed catalogue classification.

The database must distinguish between:

- **Physical sources:** identifiable production origins, with their evidenced characteristics.
- **Derived stamp characteristics:** the possible characteristics of individual stamps inferred from the physical sources and their positions using original, documented rules.
- **Observed variants:** independently evidenced differences, including unintended manufacturing variations, errors and irregularities that cannot necessarily be derived from intended production characteristics.

For example, where evidence establishes that a booklet pane has an imperforate right boundary, stamps occupying positions adjoining that boundary can be identified as having an imperforate right edge. The derivation depends on the evidenced construction and layout of the pane, not on an imported list of catalogue entries.

A derived possibility must not be presented as evidence that an individual stamp has actually been observed.

The objective is to account for every observably distinct Machin stamp, not merely those already recognised as separate varieties by existing catalogues. Conversely, different physical sources may produce stamps that cannot be distinguished in isolation. The database must be capable of representing that ambiguity rather than implying an identification that cannot be justified.

## Identification

The identification process should begin with all the possible sources of a stamp and progressively eliminate those inconsistent with its observed characteristics. An unknown characteristic, whether of the stamp being examined or of a candidate source, must not eliminate an otherwise compatible candidate.

The collector should not need to know in advance which varieties exist or which distinctions are significant. The database should make those possibilities apparent and support further examination of the stamp where necessary.

The result may be a single identifiable source, a set of possible sources, or an unresolved identification where the available evidence is insufficient.

## Relationship to existing catalogues

Open Machin is not intended to reproduce the Stanley Gibbons or Deegam catalogue structures. It will establish an independent model based on physical sources, production characteristics and observable differences.

Existing catalogues and other research are valuable sources of evidence, particularly for filling gaps and resolving discrepancies. They will not be used as the starting dataset or to determine the physical-source data model, identifiers or coverage of Open Machin. Bookmark Catalogue booklet types may guide workbook grouping only, within the project's rights controls.

Catalogue numbers may eventually be associated with physical-source records or derived stamp characteristics in a separate, optional cross-reference layer, subject to verified permissions and rights. Open Machin will use its own independently defined identifiers.

## The database

The database is the central deliverable of the project. It should capture the relationships between physical sources, their construction and production characteristics, derived stamp characteristics and independently observed variations. Catalogue cross-references, if authorised, form a separate layer.

Information must be supported by documented evidence, with its provenance recorded. Physical sources must be distinguished from evidence sources: a physical source is the production object or form from which stamps originate; an evidence source is the specimen, publication, archive record or other material used to establish a fact about it.

Maintain a concise free-text provenance field per physical source record, with publication references and attribute-specific details where necessary to identify significant evidence, discrepancies, corrections or uncertainty. Retain the originating physical source, relevant position or position class, and derivation rule for each inferred characteristic. Conflicting evidence and gaps in knowledge must remain visible until they can be resolved.

The integrated physical-source records are maintained as authoritative XLSX files in this repository, with immutable source IDs independent of their file location. Research and reconciliation take place before those records are committed; StampCat deterministically compiles the derived catalogue from them. Original evidence is kept outside the repository, with references in the source records and the shared [reference register](references.xlsx). The [source file conventions](Sources/README.md) define the hierarchy and workflow.

The database will provide the foundation for applications that make Machin stamp identification and collecting more accessible.

## Research strategy

The first research task is to establish the most complete possible inventory of physical sources, beginning with sheets, booklets and coils and populating the agreed [source hierarchy](Sources/README.md).

Research will proceed in two passes:

1. **Primary-source inventory.** Establish what the Post Office and Royal Mail actually produced, using contemporary publications, issue announcements, production records, technical specifications, relevant British Philatelic Bulletin issues, archive records and available physical specimens. Establish the physical sources and as many of their characteristics as possible, and document gaps and uncertainties. Preserve a dated and cited baseline in Git before proceeding to the second pass.
2. **Supplementation and reconciliation.** Consult Deegam, Stanley Gibbons, Bookmark and other philatelic sources to investigate missing physical sources, characteristics, variations and discrepancies. Subject to the applicable rights controls, record individual factual findings in the Open Machin model. Distinguish new information from independent corroboration and maintain versioned changes against the first-pass baseline.

Once the physical sources and their characteristics are established, independently developed rules will be used to derive the possible characteristics of individual stamps and support the identification process.

## Copyright and database rights

Open Machin will develop its own data model, physical-source identifiers and derivation rules. It will not reproduce or reconstruct another catalogue, its selection or arrangement, proprietary classifications, original descriptions, illustrations or valuations.

The project will record factual findings in its own structured fields, with provenance and source-specific rights assessments. Neither attribution nor the integration of information from several sources is sufficient on its own to clear reuse rights. Systematic extraction from protected compilations and reuse of protected material must not proceed without appropriate clearance. These principles apply equally to primary publications, specialist catalogues, intermediary sources, images, research materials and public releases.

The project is being developed on the basis that its outputs may be redistributed and used commercially. See [Copyright and database rights guidelines](copyright-guidelines.md) for the detailed research and rights-control policy.

## Potential use of AI

An AI-based question-answering system is a possible application of the independently developed data. If AI training is pursued, its stamp-related training material must be limited to lawfully obtained objective facts, such as dimensions, denomination, perforation, colour, phosphor, printing, paper, issue date, printer and format. Existing catalogue wording, illustrations, analysis, numbering, classification and arrangement are excluded.

AI must not be used as a means of reproducing or circumventing the restrictions on existing catalogues. Whether a proposed training approach is legally permissible remains to be established; restricting training to facts does not itself resolve the questions of extraction and database rights. No decision to train a model or adopt a specific AI architecture has been made.
