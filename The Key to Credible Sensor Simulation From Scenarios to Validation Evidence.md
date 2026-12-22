<!-- source: 数据闭环/置信度认证/传感器/The Key to Credible Sensor Simulation From Scenarios to Validation Evidence.md -->

← [[Home]] · [[分类 · 数据闭环]]

---

---
title: "The Key to Credible Sensor Simulation: From Scenarios to Validation Evidence"
source: "https://www.persival.de/post/the-key-to-credible-sensor-simulation-from-scenarios-to-validation-evidence"
author:
  - "Philipp Rosenberger"
published: 2026-07-23
created: 2026-07-31
description: "Credible sensor simulation is not about modeling everything. Learn how scenarios, measurements, and validation evidence create trust."
tags:
  - "clippings"
---
As virtual testing becomes increasingly important, one question is being asked across the industry: **How can we determine whether a sensor simulation is credible enough for its intended use case?**

Many teams approach this challenge from the perspective of the sensor model itself. They discuss model fidelity, physical accuracy, or the number of effects that should be included.

We believe the starting point should be different: Credible simulation begins with understanding which physical effects actually influence the scenarios that matter.

## Start with Scenarios, Not Models

Every sensor model is built for a purpose. An ADAS function must handle specific Euro NCAP scenarios. An autonomous drone faces different environmental conditions than an automated agricultural machine or a railway perception system.

**The first step is therefore identifying the relevant scenarios and determining which sensor effects influence their outcome.**

For example, some scenarios heavily depend on detection range and sensitivity, while others are influenced by angular accuracy, resolution, weather effects, or material characteristics.

![

Scenario-based relevance analysis for radar sensor simulation, mapping Euro NCAP AEB scenarios to sensor effects such as detection range, sensitivity, and angular accuracy, with a ranking of effect importance from critical to medium for sensor model validation.](https://static.wixstatic.com/media/4a45ba_057f1a171eb946a5b20697cba9dd364d~mv2.png/v1/fill/w_1110,h_624,al_c,q_90,usm_0.66_1.00_0.01,enc_avif,quality_auto/4a45ba_057f1a171eb946a5b20697cba9dd364d~mv2.png)

Mapping and ranking radar effects by scenarios to derive the sensor effect relevance

By mapping scenarios to sensor effects, their relevance can be ranked and prioritized. Effects can be classified as critical, relevant, or negligible for the target application.

This immediately creates transparency about where development and validation efforts should be focused.

## Validate the Effects That Matter

Once the relevant effects are known, validation becomes much more structured. Instead of validating an entire sensor model as a black box, individual effects can be compared against measurements and reference data. Detection performance, weather influence, material behavior, propagation effects, and other relevant characteristics can be assessed independently.

This approach creates a direct connection between requirements, implementation, and evidence. Equally important, it allows simulation teams to **avoid spending effort on effects that have little impact** on the target scenarios while focusing on those that determine system behavior.

## From Effect Validation Back to Scenario Coverage

The real objective is understanding which scenarios can be simulated credibly based on the available validation evidence.

**Validation of individual effects is not the final goal.**

![Sensor effect validation matrix showing how validated radar sensor effects are mapped back to Euro NCAP scenarios, enabling traceable scenario coverage and identification of which scenarios can be simulated credibly within a defined ODD.](https://static.wixstatic.com/media/4a45ba_c1c951bd15d84c1ab1deefcfe0949a19~mv2.png/v1/fill/w_1110,h_624,al_c,q_90,usm_0.66_1.00_0.01,enc_avif,quality_auto/4a45ba_c1c951bd15d84c1ab1deefcfe0949a19~mv2.png)

Sensor effect map showing the covered credible scenarios after effect-wise model validation

By mapping validated effects back to the scenarios that depend on them, it becomes possible to determine where sufficient credibility has been achieved and where additional validation is required.

**The result is a transparent chain connecting requirements, effects, measurements, validation results, and scenario coverage.**

Rather than claiming that a model is generally realistic, this approach provides evidence for the specific scenarios the model is intended to represent.

## Credibility Requires Continuous Validation

Validation is often treated as a final project milestone. In reality, **it is a continuous process.**

New measurement data becomes available. Sensor models evolve. Additional effects are integrated. Customers deploy models on new platforms and architectures. Every change potentially impacts the credibility argument.

![Continuous validation workflow with Persival Avelon for sensor models, combining measurement data, automated re-simulation, and CI/CD-based validation pipelines to continuously assess model credibility as new effects, data, and platforms become available.](https://static.wixstatic.com/media/4a45ba_3e7a482725ca49d9bc570306f84e60cd~mv2.png/v1/fill/w_1110,h_624,al_c,q_90,usm_0.66_1.00_0.01,enc_avif,quality_auto/4a45ba_3e7a482725ca49d9bc570306f84e60cd~mv2.png)

Continuous validation with Avelon

For this reason, we believe that sensor simulation requires continuous validation. Measurement data, re-simulation, automated evaluation, and reporting should become part of an ongoing workflow rather than a one-time exercise.

At Persival, this includes dedicated sensor performance measurements, automated evaluation pipelines, and continuous validation workflows that allow models to be re-assessed whenever new data or model updates become available. **This not only improves credibility but also significantly increases efficiency.**

## The Key to Credible Sensor Simulation

Sensor simulation does not become credible because every imaginable physical effect is modeled. It becomes credible when relevant scenarios are identified, the underlying sensor effects are understood, those effects are validated against measurements, and the resulting evidence can be traced back to scenario coverage.

**This is the workflow we follow at Persival.**

And it is why we believe that credible sensor simulation is not a future vision.

The necessary building blocks already exist. The key is applying them in a systematic and continuously validated process.

[![Continuous V&V for Sensor Simulation: How to Build Credible Sensor Models Iteratively](https://static.wixstatic.com/media/e3bc07_06f959196ceb40fdb8386c8100f8eb43~mv2.jpg/v1/fill/w_434,h_245,al_c,q_80,usm_0.66_1.00_0.01,enc_avif,quality_auto/e3bc07_06f959196ceb40fdb8386c8100f8eb43~mv2.jpg)](https://www.persival.de/post/continuous-v-v-for-sensor-simulation-how-to-build-credible-sensor-models-iteratively)