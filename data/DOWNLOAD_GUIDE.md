# Download and access guide — MTL-SOLO-AI-052-customer-enquiry-routing

Reviewed 30 December 2026. Start here **before writing any analysis or modelling code**. Use the approved dataset/edition and complete the main README's scope and deliverables; these are acquisition options, not new projects.

## Recommended approach

**Recommended: original CSVs if you cannot use Hugging Face.** Click train and test CSV, or download the small pinned Parquet files. Existing Mettelo archive: [banking77_complete.zip](raw/banking77_complete.zip) (approximately 764 KB; GitHub authentication may be required). Use it only after inspecting members, attribution and official split counts. CSV category is the human-readable intent; Parquet integer label requires the published feature-name mapping, do not infer alphabetic order. Check train/test are 10,003/3,080 records in the official corpus, then filter the same selected intents independently; retain original test split. Use original files if local bundle differs. First checkpoint: one text/category pair from each split and a frequency table.

## Download options

| Option | Clickable download or source | Type |
|---|---|---|
| 1 | [Train Parquet (295 kB)](https://huggingface.co/datasets/PolyAI/banking77/resolve/8eed2b348ec07d40ffbe91dcc4718e2f0f977714/data/train-00000-of-00001.parquet?download=true) | File, export or API endpoint |
| 2 | [Test Parquet (93 kB)](https://huggingface.co/datasets/PolyAI/banking77/resolve/8eed2b348ec07d40ffbe91dcc4718e2f0f977714/data/test-00000-of-00001.parquet?download=true) | File, export or API endpoint |
| 3 | [Original PolyAI train CSV](https://raw.githubusercontent.com/PolyAI-LDN/task-specific-datasets/master/banking_data/train.csv) | File, export or API endpoint |
| 4 | [Original PolyAI test CSV](https://raw.githubusercontent.com/PolyAI-LDN/task-specific-datasets/master/banking_data/test.csv) | File, export or API endpoint |
| 5 | [Original PolyAI source and labels](https://github.com/PolyAI-LDN/task-specific-datasets/tree/master/banking_data) | Navigation / alternative |
| 6 | [Hugging Face dataset card](https://huggingface.co/datasets/PolyAI/banking77) | Navigation / alternative |

Use the file links rather than downloading the entire source repository. Alternatives are publisher sources or official catalogue routes for the **same data** unless the project already states a bounded fallback. They are not interchangeable editions. Do not obtain an unrelated dataset from an unverified repost. Source links/metadata were identified in the publisher listing or prior project source register; constructed ArcGIS exports and binary endpoints have not been end-to-end downloaded in this review. If a link fails, follow its publisher page, record the exact actual file and report unresolved failures. A web crawler being unable to read a binary is not proof it is unavailable in a browser.

## How to save a file (Windows, macOS, Linux)

1. Make `data/raw/` in your local project. Click a direct file link; if it opens a CSV/JSON in the browser, use Save As (not Save Webpage HTML). On GitHub file view use Download raw file; on Hugging Face use a /resolve/ link instead of the preview.
2. If the browser is unreliable, use terminal in repository root. Example (replace URL and extension with the required file; on Windows use curl.exe):

```sh
curl -L --fail --retry 3 -o "data/raw/source-file.ext" "PASTE_EXACT_FILE_URL_HERE"
```

For a partial **large** transfer, when server supports byte ranges, use the same URL and destination with `curl -L --fail --retry 3 -C - -o "data/raw/source-file.ext" "PASTE_EXACT_FILE_URL_HERE"`. If the server declines Range, retry from scratch; do not append mismatched editions. Check disk space before downloading or unzipping. Streaming/chunking is not a guarantee of reduced network traffic.
3. Confirm the file is not a login page or error HTML. A ZIP should open in an archive utility, ODS/XLSX in Calc/Excel, Parquet with DuckDB/pandas, CSV/JSON with a preview/parser. Record filename, observed size, acquisition date, source revision, hash and actual fields in [source manifest](metadata/SOURCE_MANIFEST.md). Windows: `Get-FileHash path -Algorithm SHA256`; macOS/Linux: `shasum -a 256 path`.
4. Complete the **data readiness gate**: open at least five records or source cells; document grain, actual fields and units, scope, duplicate/missing/suppression checks and counts after filtering. If lookup or join needed, prove the actual key and compare row counts. Do not proceed or hand in a blank dashboard if required data cannot be acquired; inform the reviewer with URL/error and use only a documented equivalent alternative.

## Rights and access

Use [data guidance](README.md) and [source register](SOURCE_REGISTER.md) for licence/attribution. Keep raw source files in local working storage unless redistribution is permitted and approved. The acquisition guide is not a blanket licence or a promise every server is always online. Existing locally bundled archives should be checked against upstream licence and file contents before use. Do not claim a dataset was downloaded or validated until evidence exists.
