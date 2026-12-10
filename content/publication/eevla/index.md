---
title: 'Edge-Expert VLA: Efficient Multi-View Integration for Vision-Language-Action Models'
authors:
- Sohyun An
- Jieyu Lin
- Anxhelo Diko
- Ziyun Li
- Vikas Natesh
- Gianmarco Ottavi
- Ennio Salemi
- Cho-Jui Hsieh
- Yuchen Cui
- Chiao Liu
- Barbara De Salvo
- Stefano Ambrogio
date: '2026-12-09'
publishDate: '2026-12-09T13:06:13.819600Z'
publication_types:
- manuscript
publication: '*arXiv*'
# doi: 10.48550/arXiv.2305.16943
abstract: Vision-Language-Action (VLA) models benefit from complementary camera views that mitigate occlusions and limited visibility in robotic manipulation. However, conventional multi-view processing increases visual encoding costs and introduces numerous visual tokens into the large Vision-Language Model (VLM), substantially increasing computation during training and inference. We propose \textbf{Edge-Expert VLA (EE-VLA)}, an efficient and scalable framework that preserves the host VLA's original vision--language pathway while assigning lightweight visual experts to additional cameras. Each expert extracts a single compact token that directly conditions action generation, reducing visual encoding and action-side costs while bypassing the large VLM. These decoupled experts can operate in parallel with the host VLA's vision--language processing or be deployed near their respective cameras to further reduce central computational load. Across three manipulation benchmarks using GR00T N1.7 and $\pi_{0.5}$ models, EE-VLA achieves comparable or improved performance over conventional full multi-view processing. On RoboCasa-GR1-Tabletop-Tasks, five-camera EE-VLA achieves 66.3\% success rate with GR00T N1.7, compared with 66.1\% for conventional processing and 51.2\% for the single-camera baseline. With $\pi_{0.5}$, EE-VLA achieves 59.2\% versus 45.2\% for conventional processing. Scaling from one to five cameras increases inference FLOPs by only 25.0\% with EE-VLA, compared with 214.5\% conventionally, while also reducing training costs and inference latency. Further analyses reveal how complementary viewpoints improve robustness to camera disruptions and policy learning efficiency, and characterize the contribution of individual views to action prediction. Overall, EE-VLA provides a scalable approach to leveraging multi-view perception in VLA models with substantially reduced computational overhead.
tags:
- Physical AI
- VLA
- Perception
- Efficiency
links:
- name: Paper
  url: https://drive.google.com/file/d/1_18IMz54kO2__hwpWgI1ht2GlIZBVcGq/view?usp=drive_link
---
