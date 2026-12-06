---
title: The empirical bottleneck in epidemic modeling
date: 2026-11-23
draft: true
description: Implementation is only one part of the problem; data and model validation often matter more.
---
Implementing a compartmental epidemic model is often straightforward. The more difficult question is whether the model represents the system we intend to study and whether the available data can support its conclusions.

Disease data are imperfect. Cases may be missed, surveillance effort may change, and reporting may occur at a different spatial or temporal scale from the process we want to model. Even detailed demographic data cannot compensate for every gap in observed transmission.

Consider a model intended to estimate epidemic spread across counties when surveillance data are available only at the state level. The model can generate county-level predictions, but the ability to generate them should not be confused with the ability to validate them. Different assumptions about local transmission and mobility may fit the same aggregate series.

This suggests that progress in epidemic modeling depends not only on better algorithms, but also on better measurements, explicit observation models, and stronger ways of evaluating alternative explanations. Faster implementation is helpful; it does not remove those empirical constraints.
