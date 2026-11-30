---
title: "Continual learning: the impact of task similarity"
excerpt: "How does similarity between tasks affect a neural network that learns them one after another? Using a teacher–student setup trained with online SGD, we examine when shared structure between tasks limits forgetting and supports transfer."
date: 2022-05-27
info: "Neural Networks course project (Prof. Sebastian Goldt) · SISSA · May 2022"
authors: "Lorenzo Bardone, Ariel Surya Boiardi, **Harshith Gowrachari**"
header:
  teaser: portfolio/continual-learning.jpg
pdf: /files/ContLearn_presentation.pdf
share: false
---

![Teacher–student setup for continual learning](/images/portfolio/continual-learning.jpg)

Course project for *Neural Networks* (Prof. Sebastian Goldt), SISSA, May 2022, with Lorenzo Bardone and Ariel Surya Boiardi.

Continual learning asks a neural network to learn several tasks in sequence, where the main obstacle is catastrophic forgetting: training on a new task degrades performance on earlier ones. We investigated how the similarity between consecutive tasks shapes this behaviour, and when common structure between tasks reduces forgetting and helps knowledge carry over from one task to the next.

We modelled the tasks with two teacher networks whose weights have a controlled overlap, and trained a two-layer student on them one after the other with online SGD. Beyond the effect of task similarity on forgetting, we looked at repeated task switches, the correlations of student neuron activations, and a single-head student variant.

<span class="pub-links">[PDF](/files/ContLearn_presentation.pdf)</span>
