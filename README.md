# Tracing publication metadata changes in a newspaper title

**Impresso@BnF Datathon – Group 6 | Paris, 28–30 October 2026**

This project explores how printing and publishing information found in newspaper colophons changes over time, using the British Library’s *Kingsland Times and General Advertiser* (London, 1860–1863) as a case study. The aim is to support catalogue enrichment and historical research into printing and publishing.

## Contributors

- Nana Yaw Agyeman – British Library
- Rossitza Atanassova – British Library
- Claire O’Halloran – British Library
- Juna Janone – C2DH

With thanks to the Impresso team for technical support.

## Notebook

[Impresso Colophon Project – Colab notebook](Impresso_Colophon_Project_Final_Colab.ipynb)

The notebook documents the approaches attempted during the datathon, their limitations, and the subsequent re-OCR workflow:

1. Explore Impresso Datalab and identify candidate last pages.
2. Export content items from the Impresso Web App using the OCR-quality facet (≥ 0.84).
3. Filter for pages 4 and 8, and attempt keyword-based and coordinate-based colophon identification.
4. Use high-resolution IIIF crops of likely colophon regions, manually review the crops, and re-transcribe them using PaddleOCR.
5. External model assisted annotation.
6. Summarise the original group findings and explore structured publication metadata.

## Data

See [data/README.md](data/README.md) for required inputs, provenance, expected columns and instructions for obtaining the data.

## Run in Google Colab

1. Download the notebook above and open it at <https://colab.research.google.com/> (File → Upload notebook).
2. Obtain the two required input files listed in the data README. Upload them to `/content` or mount Google Drive and change `DATA_DIR` in the configuration cell.
3. Run the setup and workflow cells in order. Restart the session after package installation if required, and rerun configuration cells. Use the CPU build of PaddlePaddle for OCR; do not install the GPU build alongside Colab's PyTorch without checking dependency compatibility.
4. For the optional Qwen stage, select a GPU runtime (e.g. T4) and use Colab's existing PyTorch installation. Review pilot annotations before enabling the full batch. Set `RUN_MODEL = False` if you only want to run the historical workflow.
5. Download or save generated files from `outputs/` before resetting the runtime. If an existing OCR spreadsheet is available, set `OCR_PATH` to that file and follow the annotation-only instructions in the notebook.


## Acknowledgements and rights

This work uses [Impresso – Media Monitoring of the Past](https://impresso-project.ch/).
