---
layout: page
title: Visual Grounding in Multimodal LLMs
# Previous description: We study how multimodal large language models locate objects and their parts from phrases such as “the mug’s handle.”
description: We study how multimodal LLMs visually ground/locate natural language queries, improving grounding abilities through reasoning, post-training, self-critique and refinement.
img: assets/img/visual-grounding.png
importance: 1
related_publications: false
category: work
ongoing_projects:
  - title: Self-refinement in Multimodal LLMs with Reinforcement Learning
    thumbnail: /assets/img/publication_preview/self-refinement.svg
    alt: A model revises a box around a mug to enclose just the handle.
    caption: We study whether reinforcement learning can improve visual grounding by teaching multimodal LLMs to reason about how well a predicted box matches the request and revise it when needed.
---

{% comment %}
Visual grounding means locating the part of an image that a phrase describes. We study how multimodal large language models locate objects and their parts, and how vision transformers identify features that distinguish similar species.
{% endcomment %}

### Ongoing Project

{% comment %}
#### Self-refinement in Multimodal LLMs with Reinforcement Learning

We are studying how self-refinement through reasoning can enable multimodal LLMs to obtain better visual grounding.
{% endcomment %}

{% for project in page.ongoing_projects %}
<div class="d-flex flex-column flex-sm-row align-items-start" style="margin-bottom: 20px;">
    {% if project.thumbnail %}
    <img class="flex-shrink-0 mb-2 mb-sm-0" src="{{ project.thumbnail | relative_url }}" alt="{{ project.alt | escape }}" width="150" style="margin-right: 20px; height: auto;">
    {% endif %}
    <div>
        <h4 style="margin: 0 0 4px; font-size: 16px;">{{ project.title | escape }}</h4>
        <p style="margin: 0; font-size: 14px;">{{ project.caption | escape }}</p>
    </div>
</div>
{% endfor %}

### Papers
{% comment %}
<div class="d-flex flex-column flex-sm-row align-items-start" style="margin-bottom: 20px;">
    <a class="flex-shrink-0 mb-2 mb-sm-0" style="margin-right: 20px;" href="https://arxiv.org/pdf/2607.15374#page=1">
        <img src="/assets/img/publication_preview/visual-grounding-mug.png" alt="The model locates a mug first and then marks its handle." width="150" style="height: auto;">
    </a>
{% endcomment %}
<div style="margin-bottom: 20px;">
    <a class="d-block mb-3" href="https://arxiv.org/pdf/2607.15374#page=1">
        <img class="img-fluid w-100" src="https://github.com/sajeedmehrab/op-hrg/raw/main/assets/teaser.png" width="2484" height="542" alt="The model locates a mug, inspects a crop of its handle, and refines the bounding box around the handle.">
    </a>
    <div>
        <h2 style="margin: 0; font-size: 16px;">Reasoning-Guided Part-Level Visual Grounding via Reinforcement Learning</h2>
        <p style="margin: 0; font-size: 14px; color: #666;">Kazi Sajeed Mehrab, Hani Alomari, Najibul Haque Sarker, Chia-Wei Tang, Zaber Ibn Abdul Hakim, Anuj Karpatne, Chris Thomas</p>
        <p style="margin: 0; font-size: 12px; color: #666;">European Conference on Computer Vision (ECCV 2026)</p>
        <p style="margin: 0; font-size: 12px;">
            <a href="https://link.springer.com/chapter/10.1007/978-3-032-37383-0_34">Paper</a> |
            <a href="https://arxiv.org/pdf/2607.15374">arXiv PDF</a>
        </p>
    </div>
</div>

{% comment %}
<div class="d-flex flex-column flex-sm-row align-items-start" style="margin-bottom: 20px;">
    <a class="flex-shrink-0 mb-2 mb-sm-0" style="margin-right: 20px;" href="https://openaccess.thecvf.com/content/CVPR2025/papers/Chowdhury_Prompt-CAM_Making_Vision_Transformers_Interpretable_for_Fine-Grained_Analysis_CVPR_2025_paper.pdf#page=7">
        <img src="/assets/img/publication_preview/prompt-cam-attention.png" alt="Bird and dog photos beside attention maps highlighting their distinguishing features" width="150" style="height: auto;">
    </a>
    <div>
        <h2 style="margin: 0; font-size: 16px;">Prompt-CAM: Making Vision Transformers Interpretable for Fine-Grained Analysis</h2>
        <p style="margin: 0; font-size: 14px; color: #666;">Arpita Chowdhury, Dipanjyoti Paul, Zheda Mai, Jianyang Gu, Ziheng Zhang, Kazi Sajeed Mehrab, …, Anuj Karpatne, Tanya Berger-Wolf, Yu Su, Wei-Lun Chao</p>
        <p style="margin: 0; font-size: 12px; color: #666;">Conference on Computer Vision and Pattern Recognition (CVPR 2025)</p>
        <p style="margin: 0; font-size: 12px;">
            <a href="https://ieeexplore.ieee.org/abstract/document/11093625">Paper</a> |
            <a href="https://openaccess.thecvf.com/content/CVPR2025/papers/Chowdhury_Prompt-CAM_Making_Vision_Transformers_Interpretable_for_Fine-Grained_Analysis_CVPR_2025_paper.pdf">PDF</a>
        </p>
    </div>
</div>
{% endcomment %}
