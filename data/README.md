# Data Sources and Acquisition

**Start with [Download and access guide](DOWNLOAD_GUIDE.md).** It contains direct/alternative source links and the data readiness gate.


## Required dataset
**PolyAI BANKING77 (13,083 labelled banking customer-service queries, 77 intents)**

https://huggingface.co/datasets/PolyAI/banking77

## Acquisition steps
Download Parquet train/test files from the Files tab or use `datasets.load_dataset("PolyAI/banking77")`. Use the published train/test split. Choose 8–12 distinct intents with enough cases in both splits; freeze names before evaluation; retain the official test labels for evaluation, not training.

1. Record publisher, exact selected dataset/file/version URL and date of access before processing.
2. Preserve the source file locally in `data/raw/`; inspect the original headers and source notes. For generated sample data retain version/seed/configuration. Record file size and SHA-256 where practical.
3. Record the fixed scope/subset, data grain, field mapping and actual rows retained. Save derived or cleaned records to `data/processed/`; use relative/configurable paths.
4. Complete the [source manifest](metadata/SOURCE_MANIFEST.md) and data dictionary. If the official download changes or necessary fields are unavailable, stop and report it before using an alternative; use only documented fallback options in the brief.

## Key fields and grain
text (enquiry), label (integer intent mapped using dataset feature names); split. Intent names are from the dataset, not invented departments.

## Licence and attribution
CC BY 4.0; credit PolyAI and Casanueva et al., Efficient Intent Detection with Dual Sentence Encoders (2020); record any filtering.

For CC BY 4.0 information see https://creativecommons.org/licenses/by/4.0/. For OGL see https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/. Record any asset-specific exception and keep upstream notices if redistribution is permitted. Source-link access is used by default: this specification does not mirror raw data, and does not give permission to redistribute files beyond their upstream licences. No personal/confidential data may be added; no re-identification. Keep business context clearly labelled as fictional.

## Data handling
Do not commit bulk source data, model weights, secrets or personal information. Record acquisition and transformation commands. Preserve source codes and note missingness, revisions, measurement definition, sampling and limitations. A small derived aggregate may be included if licence and privacy checks permit it.


## Source freeze and data quality checkpoint
Read [source register](SOURCE_REGISTER.md) before acquisition. Record exact URI/version, bytes/hash, file/member name, observed schema/rows and licence notices. Complete field mapping and freeze project scope before analysis. No raw files are bundled by this master.


## Practical first steps

Follow the [main README's dataset instructions](../README.md#2-start-here-get-the-data) and the [guided walkthrough](../project/GETTING_STARTED.md#milestone-1--first-working-session-3090-minutes-excluding-large-downloadsinstallation) for the exact publisher navigation, file selection and first inspection. Record observed source version before work. Provider-listed links may change; large downloads have not been executed as part of this specification update.
