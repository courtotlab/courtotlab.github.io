---
title: 🎉 LEI is now published!
author: melanie-courtot
tags: publication
image: images/news/20250829_LEI_flower.png
---

I'm very happy to share that our open access paper "[LLM-based clinical data extraction for a large cancer registry, the Ontario Hereditary Cancer Research Network](https://doi.org/10.1093/jamiaopen/ooag227)" has been published in *JAMIA Open*!

This is a special milestone as the first peer-reviewed paper from [Andrés Felipe Melani De La Hoz](/members/andres-melani-de-la-hoz.html), the first PhD student in the Courtot lab, who led the work. Andrés shares first authorship with [Pratham Hemlani](/members/pratham_hemlani.html), our first summer intern, and [Jochen Weile](/members/jochen-weile.html). Congratulations to all three!

{%
  include figure.html
  image="images/news/20250829_LEI_logo_long.png"
  caption="LEI stands for LLM-based Extraction of Information"
  height="300px"
%}

The paper builds on the [preprint we shared in August 2025](/2025/08/29/LEI_paper.html). Registries like OHCRN depend on genetic test reports that often arrive as scanned PDFs, and scraping that data by hand is slow. LEI reads the reports and extracts the structured data for a curator to review.

{%
  include figure.html
  image="images/news/20261130_LEI_figure1.jpeg"
  caption="Overview of LEI: lab reports are digitized with OCR, then processed by an LLM, regular expressions, and a trie search, and the results are saved as JSON for the clinical research coordinator to review. Figure 1 from Melani De La Hoz et al., *JAMIA Open* 2026, reused under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)."
  height="400px"
%}

What's new since the preprint:

- LEI now runs with a locally deployed open model, so sensitive registry data stays on our own servers. It reached F1-scores between about 59% and 77% across its three extraction tasks.
- Using LEI, curators needed about half the time per report (under 8 minutes including their review, against almost 15 minutes by hand).
- Models that read the report image directly did much better than OCR on the molecular test task, so multimodal models look like the logical next step.
- The simpler tools we started with (regular expressions and a trie search) did not improve the LLM's results with newer models.

LEI is designed as an assistant: a human curator validates every result before it is saved in the registry. The code is open source, and can be installed from PyPI or from [GitHub](https://github.com/courtotlab/ohcrn_lei).

A big thank you to our OHCRN collaborators, to co-supervisor Benjamin Haibe-Kains, to the laboratories that shared sample reports, and to the Ontario Institute for Cancer Research and the Government of Ontario for their support. Pratham's work was supported by a T-CAIREM award.

🔗 Read the paper [here](https://doi.org/10.1093/jamiaopen/ooag227).
