---
title: "Towards More General Control of Diffusion Models Using Jeffrey Guidance"
collection: publications
category: conferences
permalink: /publication/2026-06-11-towards
date: 2026-12-08
venue: 'Advances in Neural Information Processing Systems (NeurIPS)'
venue_short: 'NeurIPS 2026'
authors: 'Raphaël Razafindralambo, Rémy Sun, Frédéric Precioso, Jes Frellsen, Pierre-Alexandre Mattei'
paperurl: 'https://arxiv.org/abs/2606.13240'
arxiv: 'https://arxiv.org/abs/2606.13240'
code: 'https://github.com/rarazafin/jeffrey-guidance'
posterurl: '/files/posters/poster_neurips2026_jeffrey_guidance.pdf'
teaser: 'jeffrey-thumb.png'
teaser_full: 'jeffrey-fig1.png'
teaser_alt: 'Jeffrey guidance shifts the marginal p(y) to a target p*(y) through the density ratio p*(y)/p(y). On CelebA-HQ, the share of men goes from 28% without guidance to 49% with Jeffrey guidance, while most generated samples stay unchanged.'
tldr: "Jeffrey guidance steers a pretrained diffusion model so that a chosen quantity (an embedding, an attribute) follows a prescribed target distribution. It relies on Jeffrey's rule of conditioning, which updates marginals while changing the joint distribution as little as possible. Applications include lower FID on CIFAR-10 and FFHQ, and fairness constraints on CelebA-HQ."
citation: 'R. Razafindralambo, R. Sun, F. Precioso, J. Frellsen, P.-A. Mattei (2026). &quot;Towards More General Control of Diffusion Models Using Jeffrey Guidance.&quot; <i>Advances in Neural Information Processing Systems (NeurIPS)</i>.'
bibtex: |
  @inproceedings{razafindralambo2026jeffrey,
    title     = {Towards More General Control of Diffusion Models Using {J}effrey Guidance},
    author    = {Razafindralambo, Rapha{\"e}l and Sun, R{\'e}my and Precioso, Fr{\'e}d{\'e}ric and Frellsen, Jes and Mattei, Pierre-Alexandre},
    booktitle = {Advances in Neural Information Processing Systems},
    year      = {2026}
  }
---

Jeffrey guidance steers a pretrained diffusion model so that a chosen quantity (an embedding, an attribute) follows a prescribed target distribution, something standard guidance cannot express. It relies on Jeffrey's rule of conditioning, which updates marginal distributions towards the target while preserving the conditional structure and perturbing the joint distribution as little as possible. Targeting the distribution of Inception embeddings substantially lowers FID on CIFAR-10 and FFHQ, and the same tool enforces independence between attributes on CelebA-HQ.
