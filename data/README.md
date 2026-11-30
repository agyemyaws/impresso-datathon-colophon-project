# Research data

The original data files were not supplied with the repository starter package. Obtain the actual files used during the datathon from the team; do not recreate them from partial notebook displays.

| File | Required? | Provenance and expected contents |
| --- | --- | --- |
| `result.csv` | Yes, for sections 1–3 | Impresso Web App export of the KTGA title, 1860–1863, after applying OCR quality ≥ 0.84 (3,408 content items reported). Required columns: `id`, `facsimile.pages`, `text.content`, `text.title`. |
| `KTGA-Colophon-samples-IIIF-links.xlsx` | Yes, for re-OCR | High-resolution IIIF crop links supplied by Simon, manually reviewed by the team; 107 samples reported. Required column: `IIIF Image Link`. |

## Reuse

For the first input, select *Kingsland Times and General Advertiser* (KTGA) in the Impresso Web App, restrict to 1860–1863, apply OCR quality ≥ 0.84 and export the content items. New exports may differ from the historical snapshot. The manually reviewed IIIF list is a separate input and cannot be reconstructed reliably from the 62 keyword matches.

In Colab, upload the required files to `/content`, or set `DATA_DIR` to a folder containing both inputs. By default the notebook looks for the optional OCR spreadsheet in `DATA_DIR / 'outputs'`; set `OCR_PATH` explicitly if it is stored elsewhere.

Do not publish raw images, OCR text, restricted IIIF links, or exported metadata until the applicable rights and service terms have been checked. If redistribution is not permitted, keep this README and describe the authorised route for researchers to obtain access. Do not include credentials or access tokens.
