### Aimad Lakbabti: reading construction drawings with machine learning

I am a data and ML engineer. I build models that read construction drawings: where the walls are, how many doors,
which symbol is which, and where the legend, schedules and title block sit on a sheet. Before this I built a
document-AI pipeline that turned building documents into asset registers and maintenance forecasts.

Open to contract and full-time work in construction tech, proptech and engineering firms. Remote preferred; relocation possible.
Contact: [aimadlak7@gmail.com](mailto:aimadlak7@gmail.com)

| Repository | What it is | Headline |
|---|---|---|
| [synthetic-floorplan-walls](https://github.com/pipo-x/synthetic-floorplan-walls) | Wall segmentation trained only on generated drawings | 50,000 generated sheets are worth about 20 to 50 labelled real plans on familiar plans, and beat 10 to 1,000 real plans on internet plans |
| [drawing-door-counter](https://github.com/pipo-x/drawing-door-counter) | Door counting: fine-tuned detector + door-swing reader for vector PDFs | 99.2% of doors found, 95.0% of marks real, on 32 sheets from unseen sources |
| [drawing-sheet-regions](https://github.com/pipo-x/drawing-sheet-regions) | Finds drawing, legend, tables, notes and title block on a sheet | Fine-tuned on 1,066 hand-labelled sheets |
| [drawing-visual-search](https://github.com/pipo-x/drawing-visual-search) | Box one thing, find the rest: SAM 3 plus a small checker | Exploratory; F1 0.40 for SAM 3 alone, 0.68 with the checker |
| [sparse-drawing-decomposition](https://github.com/pipo-x/sparse-drawing-decomposition) | My professor Hicham Janati's idea: rebuild a drawing as a sparse overlay of legend symbols and line types | Beats SAM 3 on electrical and P&ID sheets, loses on floor plans |
| [aec-llm-benchmarks](https://github.com/pipo-x/aec-llm-benchmarks) | Review of 11 benchmarks for language and vision models in construction | None of them scores where a symbol is or uses the sheet's legend |
| [construction-drawing-datasets](https://github.com/pipo-x/construction-drawing-datasets) | 109 public sources of drawings, with licences and traps | Which sets are labelled, which have legends, which allow commercial use |

Every README says what its numbers do not check.

Python · PyTorch · YOLO · SAM · OpenCV · PDF and CAD vector reading · Google Cloud (Vertex AI, BigQuery, Cloud Run)
