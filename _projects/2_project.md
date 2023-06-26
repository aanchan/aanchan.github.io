---
layout: page
title: Inclusive speech processing
description: Machine perception for atypical speech patterns
img: assets/img/atypical-asr.jpg
importance: 1
category: speech
---


<div class="row">
    <div class="col-sm mt-3 mt-md-0">
       {% include figure.html path="assets/img/asr.png" title="Improving speech recognition and voice conversion for atypical speech" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Improving speech recognition and voice conversion for atypical speech
</div>
Many communication tools used by speakers with non-standard speech patterns, such as those with [dysarthria](https://en.wikipedia.org/wiki/Dysarthria), have some redundancy built into them. For example, augmentative and alternative communications (AAC),  software often have redundancy built in terms of the same information appearing as:
- An icon that represents the object of interest
- A textual orthographic representation in terms of words that describe the object of interest
- An audio rendition of the words used to describe the object

AAC icons are often not very expressive, and it might easier for the user to just speak in order to communicate. As noted in the image above, state-of-the-art speech recognizers often break when presented with atypical speech.

Our goal is to build robust speech recognizers that can **accurately transcribe speech** as well as provide a **clear audio message** for the voice sample that was input by the user.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
       {% include figure.html path="assets/img/asr-vc.png" title="Foundation models for speech recognition and voice conversion" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Foundation models for speech recognition and voice conversion
</div>

Towards this end we are focusing on some of the latest deep learning based speech recognition model and voice conversion models. We seek to leverage representations learned with semi-supervised learning to transfer knowledge to the domain of speech recognition and voice conversion.

Our work on this project is funded by Google Research through the [Research Scholar Program](https://research.google/outreach/research-scholar-program/recipients/), the [Office of the Provost at Northeastern University](https://provost.northeastern.edu/), and by [Happy Prime Inc](https://www.happyprime.io) with support from [Innovate BC's Innovator Skills Initiative Grant](https://www.innovatebc.ca/programs/isi/).



