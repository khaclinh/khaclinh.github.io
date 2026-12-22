---
layout: about
title: about
permalink: /
subtitle: AI Researcher &amp; PhD Candidate · <a href='https://www.uantwerpen.be/en/research-groups/idlab/'>IDLab, University of Antwerp – imec</a>

profile:
  align: right
  image: prof_pic.jpg # replace assets/img/prof_pic.jpg with your photo
  image_circular: false # crops the image to make it circular
  more_info: >
    <p>IDLab, University of Antwerp – imec</p>
    <p>Antwerp, Belgium</p>

# news, latest posts and selected papers are rendered in the page body below (to fit the reviewer/patent sections in between),
# so the layout's own blocks are switched off; `limit` and `scrollable` are still used.
selected_papers: false
social: true # includes social icons at the bottom of the page

announcements:
  enabled: false # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---

I am an **AI researcher** with nearly a decade of experience bridging scientific research and industrial product development.
I am currently a **PhD candidate in Applied Engineering at the [University of Antwerp – imec](https://www.uantwerpen.be/en/research-groups/idlab/)**,
supervised by [Dr. Ali Anwar](https://aanwark.github.io/) and [Prof. Siegfried Mercelis](https://www.uantwerpen.be/nl/personeel/siegfried-mercelis/), working on **domain generalization in visual perception for autonomous systems**.

Before my PhD, I led data science and ADAS perception teams at **VinFast** and **Vingroup**, building camera, lidar, radar and ultrasonic
sensor-fusion models for commercial electric vehicles, and worked as an AI engineer in Japan on autonomous driving and time-series anomaly detection.

My work has been applied from perception for electric vehicles to autonomous surface vessels, offshore robotics, road maintenance,
and wearable-sensor activity recognition. I am motivated to turn emerging AI research into robust, real-world solutions for mobility and robotics.

**Research interests**

- Domain generalization and robust object detection
- Vision foundation models, generative vision models, and representation / contrastive learning
- Multimodal sensor fusion (camera, lidar, radar) and time-series analysis
- Reinforcement learning and digital twins for robotics

**Current projects:** Horizon Europe [Inno2Mare](https://www.inno2mare.eu/) (autonomous shipping),
[imec.ICON HAIROAD](https://www.imec-int.com/en/research-portfolio/hairoad) (hybrid AI for predictive road maintenance), and [imec.ICON ORCAS](https://www.bluecluster.eu/projects/orcas-0) (offshore resilient cable and asset shielding).

See my [publications]({{ '/publications/' | relative_url }}) and [connections]({{ '/connections/' | relative_url }}) for more.

<h2><a href="{{ '/news/' | relative_url }}" style="color: inherit">news</a></h2>

{% include news_list.liquid limit=page.announcements.limit scrollable=page.announcements.scrollable %}

<h2><a href="{{ '/blog/' | relative_url }}" style="color: inherit">latest posts</a></h2>

{% include latest_posts.liquid %}

## reviewer service

- **Conferences:** WACV 2024, ICRA 2025, CVPR 2025, NeurIPS 2026
- **Journals:** IEEE Transactions on Field Robotics (T-FR), IEEE Transactions on Image Processing (TIP)

## patent

- **US patent (co-author), 2022:** Manpower management system; deep learning for human activity recognition using wearable sensors.
  [US20220067629A1](https://patents.google.com/patent/US20220067629A1/en)

<h2><a href="{{ '/publications/' | relative_url }}" style="color: inherit">selected publications</a></h2>

{% include selected_papers.liquid %}
