---
title: 'Memryoshka: Adaptive-Fidelity Video Memory for Streaming VLMs'

authors:
  - Ahmadreza Jeddi
  - Enming Zhang
  - admin
  - Shivam Chandhok
  - Mozhgan Nasr Azadani
  - Hakki Can Karaimer
  - Yize Liu
  - Leonid Sigal
  - Igor Gilitschenski
  - Konstantinos G. Derpanis
  - Marco Pavone
  - Babak Taati

author_notes:
  - Equal contribution
  - Equal contribution

date: '2026-11-01T00:00:00Z'
doi: ''
publishDate: '2026-11-01T00:00:00Z'

publication_types: ['3']
publication: arXiv
publication_short: 'arXiv'

abstract: |
  Streaming vision-language models must retain useful visual evidence over long video streams while operating under a fixed memory budget. We introduce Memryoshka, a training-free memory that stores visual tokens as nested, progressively refinable codes. As the memory fills, token representations can be shortened to lower fidelity rather than immediately discarded, allowing the system to preserve information from across the stream within a bounded budget. A utility-based allocation strategy balances fidelity across tokens and frames, and recent frames can be retained at higher fidelity for current-event questions. Across long-video and streaming benchmarks, Memryoshka improves on existing bounded-memory approaches at comparable memory sizes.
summary: Adaptive-fidelity video memory for streaming vision-language models.

tags: []
featured: false

url_pdf: ''
url_code: 'https://github.com/armenjeddi/memryoshka'
url_dataset: ''
url_poster: ''
url_project: 'https://github.com/armenjeddi/memryoshka'
url_abstract: '/publication/memryoshka/'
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
