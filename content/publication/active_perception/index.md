---
title: 'Understanding Active Perception in MLLM-Based Robot Policies'
authors:
- Sohyun An
- Tong Xie
- Cho-Jui Hsieh
date: '2026-12-09'
publishDate: '2026-12-09T13:06:13.819600Z'
publication_types:
- manuscript
publication: '*arXiv*'
# doi: 10.48550/arXiv.2305.16943
abstract: General-purpose multimodal large language models (MLLMs) have emerged as promising robot policies, yet their ability to perform reliable robotic manipulation remains limited. Despite evolving visual information needs during manipulation, existing MLLM-based robot policies predominantly rely on predefined viewpoints. In this work, we explore active perception as part of the MLLM's decision-making process, allowing the model itself to determine whether and from which viewpoints to acquire additional observations, without additional policy training. Assuming access to the complete environment state for view generation, active perception improves task success rates from 22.4\% to 56.5\% on 17 RoboLab tasks and from 26.7\% to 51.7\% on 6 Ditto-Bench Hard tasks. Without access to the complete environment state, as is typical in real-world settings, RGB-D-based view generation retains much of the improvement (49.4\% on RoboLab). We find that the policy identifies context-dependent visual information needs and selects viewpoints accordingly, with approximately 80\% of requested views adequately revealing the intended targets and 15\% partially revealing them. Beyond target visibility, 88\% of requested views provide visual information complementary to existing observations. The policy leverages acquired visual evidence in action decisions, with active perception improving action success across manipulation phases and enabling more effective failure recovery. Nevertheless, failure cases reveal persistent limitations in visual interpretation, embodiment-aware planning, and reasoning about manipulation affordances.
tags:
- Physical AI
- Agentic Robotics
- Perception
links:
- name: Paper
  url: https://drive.google.com/file/d/1_u4qqOyclGplfT1gIeChQyUOykYSWEqf/view?usp=sharing
---
