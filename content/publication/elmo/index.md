---
title: 'ELMO: Emergent Representations in Imitation Learning via Dynamic Hierarchical Action Chunking'

authors:
  - admin
  - Yang Xu
  - Nicholas Rhinehart
  - Igor Gilitschenski

author_notes:
  - Equal contribution
  - Equal contribution
  - Equal supervision
  - Equal supervision

date: '2026-11-01T00:00:00Z'
doi: ''
publishDate: '2026-11-01T00:00:00Z'

publication_types: ['3']
publication: arXiv preprint arXiv:2611.34741
publication_short: arXiv

abstract: |
  Imitation-learning policies often rely on fixed-length action chunks or separately pretrained latent-action tokenizers, which can obscure the semantic intent of a demonstrated behavior. We introduce ELMO, an end-to-end framework that jointly trains a vision-language-action planner and an observation-conditioned decoder to learn grounded latent actions directly from demonstrations. ELMO uses dynamic hierarchical action chunking: the planner selects a latent action at learned boundaries, while the decoder conditions on the current scene and robot state to execute the plan and adapt to new observations. This design produces variable-length action representations that capture task intent without a separately pretrained action tokenizer. Experiments show improved instruction grounding and generalization across simulation and real-robot tasks, including gains on the Blocks benchmark, LIBERO-Plus, and CALVIN. Jasper Gerigk and Yang Xu contributed equally.
summary: Emergent representations in imitation learning via dynamic hierarchical action chunking.

tags: []
featured: false

url_pdf: 'https://arxiv.org/pdf/2611.34741'
url_code: ''
url_dataset: ''
url_poster: ''
url_project: 'https://uoft-isl.github.io/elmo.github.io/'
url_abstract: '/publication/elmo/'
url_slides: ''
url_source: ''
url_video: ''

image:
  caption: ''
  focal_point: ''
  preview_only: true

projects: []
slides: ''
---
