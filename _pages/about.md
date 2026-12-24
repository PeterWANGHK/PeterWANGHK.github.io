---
layout: about
title: about
permalink: /
subtitle: MPhil student · Data and Systems Engineering · The University of Hong Kong
profile:
  align: right
  image: beethoven-at-sail-lab.png
  image_circular: false
  more_info: >
    <div class="caption" style="font-family: Georgia, serif; margin-bottom: 0.75rem;"><em>Beethoven at SAIL Lab</em></div>
    <p>42-14, Hong Kong Plaza</p>
    <p>188 Connaught Road West</p>
    <p>Hong Kong</p>
selected_papers: false
social: true
announcements:
  enabled: false
  scrollable: true
  limit: 5
latest_posts:
  enabled: false
---

<nav class="site-quick-links" aria-label="Explore my work">
  <a href="{{ '/publications/' | relative_url }}">Publications</a>
  <a href="{{ '/projects/' | relative_url }}">Research projects</a>
  <a href="{{ '/cv/' | relative_url }}">CV & experience</a>
  <a href="mailto:peterwang.dase@connect.hku.hk">Get in touch</a>
</nav>

I am **Zian Wang (Peter)** (<span lang="zh-Hant">王梓安</span>; Cantonese: **Wong Tsz On**). I am currently an M.Phil. student with [Department of Data and Systems Engineering](https://www.dase.hku.hk/) at the University of Hong Kong, supervised by [Prof. Chen Sun](https://scholar.google.com/citations?user=LdBn-p4AAAAJ&hl=zh-CN). Our research group directed by Prof. Sun is called [HKU-SAIL Lab](https://github.com/SAS-HKU). It is a multidisciplinary research team that combines expertise in artificial intelligence, robotics, computer vision, and human-machine interaction to create breakthrough technologies that advance the field of autonomous systems. My research now focuses on integration of data-driven methods with risk-aware frameworks for improved prediction and safe planning in whole-body embodiment application. I will continue my PhD research within the same research group starting from 2027.

Prior to joining HKU, I received the B.Eng. degree (with Honors) in Electronic and Information Engineering from [Department of Electrical and Electronic Engineering](https://www.polyu.edu.hk/eee/?sc_lang=en), The Hong Kong Polytechnic University in 2025, with thesis titled ["Advancing Cooperative Autonomous Navigation in Dynamic Environments with DRL-Optimized SLAM Hyperparameters for Enhanced Map Merging"](https://youtu.be/Ie8hh0jGMl4?si=hccqarMKl35nDsyU), supervised by [Prof. Ivan Ho Wang-Hei](https://www.polyu.edu.hk/eee/people/academic-staff-and-teaching-staff/prof-ho-ivan/).

💬 My research philosophy is: pursuing 100% open-source research outputs with reproducibility, credibility, and transparency; looking for real world deployment and potential commercial applications.

💻 My senior colleagues who work closely with me: [Dr. Zejian Deng](https://scholar.google.com/citations?user=zA_fv-QAAAAJ&hl=zh-CN); [Ms. Yiming Shu](https://github.com/YimingShu-teay); [Ms. Jiahui Xu](https://scholar.google.com/citations?user=MHa9ts4AAAAJ&hl=zh-CN).

## [News]({{ '/news/' | relative_url }})

<div class="news table-responsive">
  <table class="table table-sm table-borderless">
    {% assign updates = site.news | reverse %}
    {% for update in updates limit:5 %}
    <tr>
      <th scope="row" style="width: 20%">{{ update.date | date: '%b %Y' }}</th>
      <td>{{ update.content | remove: '<p>' | remove: '</p>' | emojify }}</td>
    </tr>
    {% endfor %}
  </table>
</div>

## [Selected publications]({{ '/publications/' | relative_url }})

{% include selected_papers.liquid %}

### Research focus

Our research focuses on cross-embodiment skill transfer, connecting navigation, arm skills, and active perception through mobile manipulation, with shared human-centric safety and interaction objectives.

{% include figure.liquid path="assets/img/cross-embodiment-skill-transfer.jpg" class="img-fluid rounded" alt="Cross-embodiment skill transfer pipeline connecting human guidance, environment understanding, and risk assessment to navigation and arm skills across mobile robots and manipulators" zoomable=true %}

### HKU-SAIL Lab research demo · 2025–2026

<figure>
  <a style="display: block; position: relative;" href="https://youtu.be/dx-rVhpalp4" target="_blank" rel="noopener noreferrer" aria-label="Watch the HKU-SAIL Lab Research Demo 2025–2026 on YouTube">
    <img class="img-fluid rounded w-100" src="https://i.ytimg.com/vi/dx-rVhpalp4/maxresdefault.jpg" alt="HKU-SAIL Lab Research Demo 2025–2026 video preview" width="1280" height="720" loading="lazy">
    <span aria-hidden="true" style="position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%); background: #c00; color: white; border-radius: 0.75rem; padding: 0.6rem 1.5rem; font-size: 2rem; line-height: 1;">▶</span>
  </a>
  <figcaption class="caption">Watch the research demo on YouTube.</figcaption>
</figure>

## [Honors and awards]({{ '/awards/' | relative_url }})

{% assign awards_page = site.pages | where: 'permalink', '/awards/' | first %}
{{ awards_page.content | markdownify }}

## [Album]({{ '/album/' | relative_url }})

Moments from different years, on campus and beyond. [Browse all photos]({{ '/album/' | relative_url }}).

{% assign album_files = site.static_files | where_exp: "file", "file.path contains '/assets/album/'" | sort: "path" | reverse %}
{% assign album_images = "" | split: "," %}
{% assign image_extensions = ".jpg,.jpeg,.png,.webp,.gif" | split: "," %}
{% for file in album_files %}
{% assign extension = file.extname | downcase %}
{% if image_extensions contains extension %}
{% assign album_images = album_images | push: file %}
{% endif %}
{% endfor %}

<div style="display: grid; grid-template-columns: repeat(auto-fill, minmax(min(100%, 260px), 1fr)); gap: 1.25rem;">
  {% for photo in album_images limit:3 %}
    {% assign path_parts = photo.path | split: "/" %}
    {% assign period = path_parts[3] | slugify %}
    {% assign caption = photo.name | remove: photo.extname | replace: "-", " " | replace: "_", " " | capitalize %}
    <figure style="margin: 0;">
      <a href="{{ '/album/' | relative_url }}#album-{{ period }}">
        <img src="{{ photo.path | relative_url }}" alt="{{ caption | escape }}" loading="lazy" decoding="async" style="display: block; width: 100%; height: 220px; object-fit: contain; border: 1px solid var(--global-divider-color); border-radius: 0.75rem;">
      </a>
      <figcaption class="caption">{{ path_parts[3] | replace: "-", " " | replace: "_", " " | capitalize | escape }}</figcaption>
    </figure>
  {% endfor %}
</div>
