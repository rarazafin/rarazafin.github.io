---
title: "Beyond Mixtures and Products for Ensemble Aggregation: A Likelihood Perspective on Generalized Means"
collection: publications
category: conferences
permalink: /publication/2026-03-04-beyond-mixtures-and-products
date: 2026-08-18
venue: '42nd Conference on Uncertainty in Artificial Intelligence (UAI)'
venue_short: 'UAI 2026'
authors: 'Raphaël Razafindralambo, Rémy Sun, Damien Garreau, Frédéric Precioso, Pierre-Alexandre Mattei'
paperurl: 'https://proceedings.mlr.press/v337/razafindralambo26a.html'
arxiv: 'https://arxiv.org/abs/2603.04204'
pmlr: 'https://proceedings.mlr.press/v337/razafindralambo26a.html'
posterurl: '/files/posters/poster_uai2026_generalized_means.pdf'
teaser: 'generalized-means-thumb.png'
teaser_full: 'generalized-means-full.png'
teaser_alt: 'Negative log-likelihood of the generalized-mean ensemble as a function of the order r: it fails for negative r and is reliable for r between 0 and 1.'
tldr: "How should the predictive distributions of an ensemble be combined? Studying normalized generalized means of order \\(r\\) through the log-likelihood, we show that only \\(r \\in [0,1]\\) (between geometric and linear pooling) guarantees systematic improvements over the individual models."
citation: 'R. Razafindralambo, R. Sun, D. Garreau, F. Precioso, P.-A. Mattei (2026). &quot;Beyond Mixtures and Products for Ensemble Aggregation: A Likelihood Perspective on Generalized Means.&quot; <i>Proceedings of the 42nd Conference on Uncertainty in Artificial Intelligence</i>, PMLR 337:5677–5699.'
bibtex: |
  @inproceedings{razafindralambo2026beyond,
    title     = {Beyond Mixtures and Products for Ensemble Aggregation: A Likelihood Perspective on Generalized Means},
    author    = {Razafindralambo, Rapha{\"e}l and Sun, R{\'e}my and Garreau, Damien and Precioso, Fr{\'e}d{\'e}ric and Mattei, Pierre-Alexandre},
    booktitle = {Proceedings of the 42nd Conference on Uncertainty in Artificial Intelligence},
    pages     = {5677--5699},
    year      = {2026},
    volume    = {337},
    series    = {Proceedings of Machine Learning Research},
    publisher = {PMLR}
  }
---

Density aggregation is central in machine learning, for instance when combining the predictions of a Deep Ensemble. The two usual choices are linear pooling (averaging probabilities) and geometric pooling (averaging logits). We study the whole family of normalized generalized means of order \\(r\\) through the lens of log-likelihood, and show that the regime \\(r \in [0,1]\\) is the only one ensuring systematic improvements over the individual distributions, which gives a principled justification for linear (\\(r = 1\\)) and geometric (\\(r = 0\\)) pooling. Outside this range we give explicit counterexamples, and experiments with Deep Ensembles on image and text classification confirm the theory.
