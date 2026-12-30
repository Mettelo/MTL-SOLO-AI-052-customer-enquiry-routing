# Data and resource register

**S1:** PolyAI BANKING77 (13,083 labelled banking customer-service queries, 77 intents)

**Publisher landing page:** https://huggingface.co/datasets/PolyAI/banking77

**Verified resource locator / file instructions:** https://huggingface.co/datasets/PolyAI/banking77/tree/main — train/test Parquet. CC BY 4.0 dataset card; 13,083 enquiries, 77 intents; selected cohort is a benchmark, not actual demand.

**Published rights/attribution:** CC BY 4.0; credit PolyAI and Casanueva et al., Efficient Intent Detection with Dual Sentence Encoders (2020); record any filtering.

**Required input / bounded scope:** 8–12 declared intents from BANKING77, published train/test splits; create validation from training only; target ≥10 held-out examples per selected class if available; 10 separate authored unknown/ambiguous examples clearly labelled test fixtures.

Download Parquet train/test files from the Files tab or use `datasets.load_dataset("PolyAI/banking77")`. Use the published train/test split. Choose 8–12 distinct intents with enough cases in both splits; freeze names before evaluation; retain the official test labels for evaluation, not training.

## Acquisition control
Master documentation records publisher/resource information, not validation of local bytes. Participant must record resolved file URL or repository revision, actual file size, SHA-256 (archive and extracted member(s) where applicable), retrieval UTC date, encoding/schema, row count, dates, license notice, credit, source selection, and any conflicting terms in [source manifest](metadata/SOURCE_MANIFEST.md). Generated datasets require seed/version and generated file hashes. Use the actual verified upstream terms; do not redistribute if unclear. Third-party licence does not imply endorsement. Raw files should remain local or sourced directly; do not bundle without file-specific licence review.

## Change control
Unexpected source schema, changed bytes or licensing uncertainty: stop, document source/version change and affected outputs; use only stated fallback or obtain approval. No unsupported datasets. Test fixtures may be authored for logic checks and must be labelled; never represent them as observed source rows.

No paid data source is required. Internet may be needed for initial download. Exact source files, permissions and local execution are not yet certified by this register.