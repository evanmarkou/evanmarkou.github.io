---
title: "Inferred Generative-Process Diversity Predicts Correlated Failure Across Language Models"
collection: publications
category: preprints
date: 2026-09-03
venue: 'arXiv preprint arXiv:2609.03422'
venue2: 'Also presented at the NeurIPS Workshop on Agents in the Wild: Safety, Security, and Beyond, Sydney, 2026'
authors: 'Ross Tieman and Evan Markou'
thumbnail: '/images/publication2-template.png' # Placeholder image
preprinturl: 'https://arxiv.org/abs/2609.03422'
abstract: 'As language models are increasingly deployed in multi-model systems, robust system function depends on constituent models failing independently. Diversity is widely observed to buffer complex systems against correlated failure, but only when the type of diversity is relevant to the failure mode of concern. Existing diversity measures compare model outputs, by token frequency or by meaning. We instead ask how differently two models produce their outputs, which Algorithmic Information Theory formalises as the normalised information distance between them, based on the length of the shortest program (generative process) converting a response from one model into a response from the other. The processes themselves cannot be observed, so we evaluate this distance through their outputs. We approximate it with Normalised Compression Distance between response byte strings, residualised against a permutation control that removes what byte frequencies and string length alone would explain. We therefore term it inferred generative-process (IGP) diversity. Estimated from responses of 38 language models to open-ended chat prompts, the measure predicts which model pairs choose the same wrong answer on ten disjoint benchmark families, beyond semantic similarity and capability, with a modest negative partial association on every benchmark (mean −0.216, 95% CI [−0.309, −0.122]). Semantic distance predicts no reduction in correlated failure once process diversity is held fixed. Five-model ensembles selected to maximise the Vendi score of the measure at fixed semantic distance converge on the same wrong answer less often than capability-matched random ensembles in every semantic band, whereas the reverse selection does not. Under majority vote, ensembles selected on the measure give about one in ten fewer wrong answers, and slightly more correct answers, than capability-matched ensembles. Because it requires only observed outputs, inferred generative-process diversity provides a practical model-free, parameter-free approach for auditing and constructing model ensembles where correlated failure limits reliability.'
bibtex: |-
    @article{tieman2026generativediversity,
    author    = {Ross Tieman and
                Evan Markou},
    title     = {Inferred Generative-Process Diversity Predicts Correlated Failure Across Language Models},
    journal   = {arXiv preprint arXiv:2609.03422},
    year      = {2026}}
---
