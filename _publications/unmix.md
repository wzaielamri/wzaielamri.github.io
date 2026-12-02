---
title: "Transfer Learning with Jukebox for Music Source Separation"
collection: publications
permalink: /publication/unmix
excerpt: 'Topics: Machine Learning, Deep Learning, Audio Signal Processing, Transfer Learning.'
date: 2022-06-10
venue: 'IFIP WG 12.5 International Conference on Artificial Intelligence Applications and Innovations (AIAI), Hersonissos, Crete, Greece'
paperurl: 'https://link.springer.com/chapter/10.1007/978-3-031-08337-2_35'
pub_type: 'full_paper'
venue_short: 'AIAI 2022'
code: 'https://github.com/wzaielamri/unmix'
pdf: '/assets/paper_files/unmix_zaielamri.pdf'
topics: ['Machine Learning', 'Deep Learning', 'Audio Signal Processing', 'Transfer Learning']
header:
  teaser: 'teasers/unmix.jpg'
citation: '<b>Wadhah Zai El Amri</b>, Oliver Tautz, Helge Ritter, Andrew Melnik (2022). &quot;Transfer Learning with Jukebox for Music Source Separation.&quot; In <i>Artificial Intelligence Applications and Innovations</i>, IFIP Advances in Information and Communication Technology, vol. 647, Hersonissos, Crete, Greece, pp. 426–433. https://doi.org/10.1007/978-3-031-08337-2_35'
---

## Abstract

In this work, we demonstrate how a publicly available, pretrained Jukebox model can be adapted for the problem of audio source separation from a single mixed audio channel. Our neural network architecture, which is using transfer learning, is quick to train and the results demonstrate performance comparable to other state-of-the-art approaches that require a lot more compute resources, training data, and time. We provide an open-source code implementation of our architecture (https://github.com/wzaielamri/unmix)

## Resources

<ul class="resources">
  <li><a href="https://github.com/wzaielamri/unmix"><i class="fab fa-github" aria-hidden="true"></i> Code</a> Our code is published online, along with all necessary checkpoints and a detailed installation guide.</li>
</ul>

## Citation

{% raw %}
```bibtex
@inproceedings{ZaiElAmri2022Jukebox,
  author        = {{Zai El Amri}, Wadhah and Tautz, Oliver and Ritter, Helge and Melnik, Andrew},
  title         = {Transfer Learning with {Jukebox} for Music Source Separation},
  booktitle     = {Artificial Intelligence Applications and Innovations},
  series        = {IFIP Advances in Information and Communication Technology},
  volume        = {647},
  pages         = {426--433},
  year          = {2022},
  publisher     = {Springer},
  address       = {Hersonissos, Crete, Greece},
  doi           = {10.1007/978-3-031-08337-2_35},
}
```
{% endraw %}