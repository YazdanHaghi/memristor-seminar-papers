# Memristor seminar papers

A reading list for a seminar on memristor materials, device behavior, and crossbar reliability. Network workloads help evaluate the hardware.

## Reading workflow

1. **Orient yourself in five minutes.** Read the abstract and conclusion. Write one sentence each for the device or array, what the authors changed, and the result they report.
2. **Collect five to eight keywords.** Use the authors' terms for the material, device structure, failure mechanism, programming method, and metric. Add a plain-language definition or a synonym when it will help with later searches.
3. **Make a figure inventory.** Log each main figure and supplementary figure separately. Save a local copy with the full panel, axes, units, color scale, and caption. Use names such as `garcia-2026-fig-03.pdf` and `garcia-2026-fig-s01.pdf`. Prefer vector PDF crops for plots and schematics. Use a high-resolution PNG when a crop includes a micrograph or other raster image.
4. **Read one figure at a time.** Record the question, what the researchers changed, the reference condition, what each panel shows, and one result. Label the evidence as a device measurement, array measurement, chip measurement, or simulation. For a schematic, follow the signal path and explain what each block does.
5. **Write one evidence row.** Record the study, figure and panel, device or array size, operating conditions, metric and units, baseline, measured or simulated result, and limitation. Keep estimates read from plots labeled as approximate.

Start with García et al., Figure 3. It plots conductance in mS against accumulated pulse time in ms for three oxide stacks. Each curve represents a different pulse width. The panels use different fixed pulse voltages, so record the voltage for each stack before comparing its conductance curve with the others.

## Paper index

| Topic | Study | Source | PDF |
| --- | --- | --- | --- |
| Materials | García et al. (2026), multilevel conductance in HfO₂, Al₂O₃, and bilayer devices | [University repository](https://uvadoc.uva.es/handle/10324/82538) · [DOI](https://doi.org/10.1016/j.sse.2025.109294) | Publisher or repository |
| Materials | Poddar et al. (2026), perovskite nanowire arrays | [DOI](https://doi.org/10.1038/s41467-026-71372-5) | Publisher |
| Materials | Kim et al. (2025), two-dimensional halide perovskite arrays | [DOI](https://doi.org/10.1038/s41565-024-01790-3) | Publisher |
| Materials | Xie et al. (2025), on-chip boron nitride memristors | [DOI](https://doi.org/10.1038/s41565-025-01988-z) | Publisher |
| Materials | Zhao et al. (2026), high-temperature memristors | [DOI](https://doi.org/10.1126/science.aeb9934) | Publisher |
| Programming and correction | Yousuf et al. (2025), layer ensemble averaging | [DOI](https://doi.org/10.1038/s41467-025-56319-6) | Publisher |
| Programming and correction | Song et al. (2024), high-precision programming | [NSF repository](https://par.nsf.gov/servlets/purl/10522054) · [DOI](https://doi.org/10.1126/science.adi9405) | Publisher or repository |
| Programming and correction | Liu et al. (2025), error-aware probabilistic training | [DOI](https://doi.org/10.1038/s41467-025-66240-7) | Publisher |
| Programming and correction | Koh et al. (2026), operando thermal behaviour | [DOI](https://doi.org/10.1039/D5NR04850H) | Publisher |
| Programming and correction | He et al. (2026), hardware-adaptive learning | [DOI](https://doi.org/10.1038/s41467-026-69958-0) | Publisher |
| Network mapping | Yu et al. (2025), full-stack computation-in-memory | [DOI](https://doi.org/10.1038/s41467-025-57183-0) | Publisher |
| Network mapping | Song et al. (2026), depthwise convolution chip | [DOI](https://doi.org/10.1002/aisy.202501225) | [PDF](papers/Song-2026-depthwise-convolution.pdf) |
| Network mapping | Yang et al. (2025), nonlinear functions for recurrent networks | [DOI](https://doi.org/10.1038/s41467-025-56254-6) | Publisher |
| Network mapping | Dalgaty et al. (2024), Mosaic in-memory computing and routing | [DOI](https://doi.org/10.1038/s41467-023-44365-x) | [PDF](papers/Dalgaty-2024-mosaic.pdf) |
| Network mapping | Tiw et al. (2026), single-spike memristive hardware | [DOI](https://doi.org/10.1038/s41928-025-01544-6) | Publisher |

## PDF attribution

- Wenhao Song et al., “A Memristor-Based In-Memory Computing System-on-Chip with Efficient Depthwise Convolution,” *Advanced Intelligent Systems*, 2026. Removed the download footer from the margin of the public copy. [Publisher and DOI](https://doi.org/10.1002/aisy.202501225) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- Thomas Dalgaty et al., “Mosaic: in-memory computing and routing for small-world spike-based neuromorphic systems,” *Nature Communications*, 2024. [Publisher and DOI](https://doi.org/10.1038/s41467-023-44365-x) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

The linked papers carry their own terms. Public PDF files here have licenses that permit redistribution under [GitHub's hosting terms](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service#d-user-generated-content). Check figure credit lines before reposting individual graphics.
