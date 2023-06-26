---
layout: page
title: Voice Collector
description: A data collection platform for atypical speech patterns
img: assets/img/voice.jpg
importance: 2
category: speech
---

**The need**
---
Today's speech recognition and voice conversion models are data hungry. There are very few publicly available datasets for those with atypical individual speech patterns. While noticing the lack of data, we did also notice a lack of tools with simple user interfaces that this user population typically needs. So we decided to build a tool that meets all of these requirements.

Inspired by projects such as [Mozilla Common Voice](https://commonvoice.mozilla.org/en) and [Uncommon Voice](https://merriekay.com/uncommonvoice) our group realized a need for a recording tool that has a very simple user interface that is not overwhelming for target user population. Our design has been inspired by a not-much-talked-about tool called [ChitChat](https://leader.pubs.asha.org/doi/10.1044/leader.NIB4.24072019.16). Our prompts have been carefully designed by a speech and language pathologist for appropriate phonetic coverage, along with prompts like numbers, phrases of daily activity and descriptions of images. These assets and prompts are meant to be highly configurable in a text file. 

**The Tech**
---
The tool has a Python backend with Flask, along with a front-end written using MaterialUI and ReactJS. Each recording session is given a unique identification and each audio file has some metadata attached to it. The metadata for each audio recording is meant to be stored in a relational database.  The audio file itself is stored in a blob store in the wav format stored at a 16KHz sampling rate. The entire recording tool is meant to be deployable using Docker. Additional features include audio validation in terms of format checks and silence and volume checks and so on. The project is meant to be released open source on the Apache 2 license.

**On Github**
---
Find us [here](https://github.com/SlangLab-NU/VoiceCollector/tree/dev) on Github 

**A screenshot**
---
<div class="row">
    <div class="col-sm mt-3 mt-md-0">
       {% include figure.html path="assets/img/voice-collector.png" title="Screenshot of VoiceCollector" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Screenshot of the VoiceCollector platform
</div>

