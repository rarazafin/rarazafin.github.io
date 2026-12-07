---
title: "When Are Two Scores Better Than One? Investigating Ensembles of Diffusion Models"
collection: publications
category: manuscripts
permalink: /publication/2026-08-18-two-scores-better-than-one
date: 2026-08-17
venue: 'Transactions on Machine Learning Research (TMLR)'
venue_short: 'TMLR 2026'
authors: 'Raphaël Razafindralambo, Rémy Sun, Damien Garreau, Frédéric Precioso, Pierre-Alexandre Mattei'
paperurl: 'https://openreview.net/forum?id=4iRx9b0Csu'
arxiv: 'https://arxiv.org/abs/2601.11444'
openreview: 'https://openreview.net/forum?id=4iRx9b0Csu'
code: 'https://github.com/rarazafin/score_diffusion_ensemble'
posterurl: '/files/posters/poster_tmlr_two_scores.pdf'
teaser: 'two-scores-thumb.jpg'
teaser_full: 'two-scores-full.jpg'
teaser_alt: 'FFHQ samples from the strongest model (FID 21.7), the weakest model (FID 28.5) and their ensemble (FID 23.5).'
tldr: "Does averaging the scores of several diffusion models give better samples? Ensembling improves the score-matching loss and the likelihood, but not consistently perceptual metrics such as FID. We investigate why, on images and on tabular data with random forests, and give theoretical insights on summing score models."
citation: 'R. Razafindralambo, R. Sun, D. Garreau, F. Precioso, P.-A. Mattei (2026). &quot;When Are Two Scores Better Than One? Investigating Ensembles of Diffusion Models.&quot; <i>Transactions on Machine Learning Research</i>.'
bibtex: |
  @article{razafindralambo2026two,
    title   = {When Are Two Scores Better Than One? Investigating Ensembles of Diffusion Models},
    author  = {Razafindralambo, Rapha{\"e}l and Sun, R{\'e}my and Garreau, Damien and Precioso, Fr{\'e}d{\'e}ric and Mattei, Pierre-Alexandre},
    journal = {Transactions on Machine Learning Research},
    issn    = {2835-8856},
    year    = {2026},
    url     = {https://openreview.net/forum?id=4iRx9b0Csu}
  }
---

Ensembling is a well-known way to improve supervised models, but its use for unconditional score-based diffusion models remains largely unexplored. We find that ensembling the scores generally improves the score-matching loss and the model likelihood, yet fails to consistently improve perceptual quality metrics such as FID on image datasets. We investigate possible explanations, such as the link between score estimation and image quality, look at tabular data through random forests, and provide theoretical insights into summing score models, which also shed light on several model composition techniques.

Code: [github.com/rarazafin/score_diffusion_ensemble](https://github.com/rarazafin/score_diffusion_ensemble)
