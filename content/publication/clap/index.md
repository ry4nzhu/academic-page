---
# Documentation: https://sourcethemes.com/academic/docs/managing-content/

title: "CLAP: Contrastive Latent-space Prompt Optimization for End-to-end Autonomous Driving"
authors:
- admin
- Yuehan He
- Boyuan Zheng
- Zesen Zhao
- Ahmad Chalhoub
- Qingzhao Zhang
- Z. Morley Mao
date: 2026-12-01T00:00:00-05:00
doi: ""

# Schedule page publish date (NOT publication's date).
publishDate: 2026-12-01T00:00:00-05:00

# Publication type.
# Legend: 0 = Uncategorized; 1 = Conference paper; 2 = Journal article;
# 3 = Preprint / Working Paper; 4 = Report; 5 = Book; 6 = Book section;
# 7 = Thesis; 8 = Patent
publication_types: ["1"]

# Publication name and optional abbreviated publication name.
publication: "AAAI Conference on Artificial Intelligence (AAAI-27)"
publication_short: "AAAI 2027"

abstract: "End-to-end autonomous driving systems powered by Vision-Language-Action (VLA) models achieve strong performance on common driving scenarios, yet remain brittle in rare but safety-critical long-tail situations such as active construction zones and complex yielding geometries. In this paper, we present a method that addresses the long-tail challenging scenes beyond data scaling and model training. We introduce CLAP (Contrastive Latent-space Prompt optimization), a location-aware adaptation framework that augments a frozen VLA driving model with per-roadblock soft prompts, optimized from crowdsourced data and retrieved on demand via Vehicle-to-Everything (V2X) communication. Our approach rests on two observations from VLAs' latent space: (i) at the VLA's hidden-state layer, scenarios from the same roadblock cluster tightly and occupy compact regions of the latent space; and (ii) within a single roadblock, long-tail and normal frames are heavily intermixed in the latent representation, making it difficult to improve one without disturbing the other. CLAP addresses this via a two-stage pipeline: supervised contrastive learning to discover a roadblock-specific hard-scene direction, followed by directionally regularized prompt optimization that selectively improves challenging frames while preserving normal frame performance. On the NAVSIM benchmark with various state-of-the-art VLA backbones, CLAP reduces challenging scenario planning error by 24% with no regression on normal frames, significantly improving planning performance."

# Summary. An optional shortened abstract.
summary: ""

tags: ["Autonomous Vehicle", "End-to-end Driving", "VLA"]
categories: []
featured: true

links:
- name: Website
  url: ./clap/index.html

url_pdf: https://arxiv.org/pdf/2605.17284
url_code: https://github.com/ry4nzhu/CLAP
url_dataset:
url_poster:
url_project:
url_slides:
url_source:
url_video:

# Featured image
# To use, add an image named `featured.jpg/png` to your page's folder.
# Focal points: Smart, Center, TopLeft, Top, TopRight, Left, Right, BottomLeft, Bottom, BottomRight.
image:
  caption: ""
  focal_point: ""
  preview_only: false

projects: []
slides: ""
---
