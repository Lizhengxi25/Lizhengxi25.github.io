---
title: Research
layout: base.njk
---

# Research

$\text{*}$ denotes equal contribution.

### SkillForgeBench: Evaluating Agent Reliability Grounded in Agent Skill Specifications

**Zhengxi Li***, Junyi Zhou*, Qiyuan Zhang, Chuhan Wu, Fuyuan Lyu, Le Tian, Xiao Zhou, Xue Liu, Chen Ma, Yufei Wang

In ICLR 2027.

- Designed and implemented a multi-stage data synthesis pipeline that generates 842 sandboxed agent tasks, using public skills as blueprints, to comprehensively evaluate the reliability of LLM agents
- Showed that satisfying all constraints simultaneously is the real bottleneck for LLM agents: eight frontier agents meet $70\%$ to $86\%$ of individual constraints, yet fully complete only $13\%$ to $41\%$ of tasks
- Traced the sources of this bottleneck: agents most often miss constraints on how a task should be done; and stronger agents gain more from skills than weaker agents ($+19.2$ vs. $+5.8$ points)

<a href="https://arxiv.org/abs/2610.14918">Read paper →</a>


    <!-- Uncomment if you have a code link -->
    <!-- | <a href="https://github.com/yourusername/pingpong-ia" target="_blank" rel="noopener noreferrer">GitHub →</a> -->


### Towards Reasoning Reuse: A New Paradigm in Model Collaboration

**Zhengxi Li***, Fuyuan Lyu*, Qiyuan Zhang, Ye Yuan, Haolun Wu, Xue Liu.

In ICLR 2026 Third Workshop on Test-Time Updates.

- Studied whether small language models can reliably reuse large language models’ reasoning steps, using accuracy and token usage as core indicators across varying reasoning lengths and prompting mechanisms.
- Designed and implemented pipelines that supply SLM with varying amounts of LLM reasoning steps to evaluate SLM accuracy, experimenting across various models and datasets to analyze the performance-cost trade-off curve.

<!-- <a href="/projects/How_Does_Spin_Rate_Affect_The_Trajectory_of_A_Ping_Pong_Ball_in_Air_.pdf" target="_blank" rel="noopener noreferrer">Read report →</a> -->

<a href="https://openreview.net/attachment?id=SiyMRNEaQE&name=pdf">Read paper →</a>


    <!-- Uncomment if you have a code link -->
    <!-- | <a href="https://github.com/yourusername/pingpong-ia" target="_blank" rel="noopener noreferrer">GitHub →</a> -->
