---
id: src-20261212-ebcfcd
type: article
title: An Adaptive Representation Learning Framework for sEMG-Based Movement Intent Detection in Upper Limb Rehabilitation - alphaXiv
date: '2026-12-12'
added: '2026-12-13'
url: https://www.alphaxiv.org/abs/2612.semg-movement-intent-rehabilitation
publisher: alphaXiv
author: null
speakers: []
expert_background: null
companies:
- adaptive
people: []
layers: []
tags:
- sweep
summary: ''
key_facts: []
takeaways: []
confidence: med
raw_file: null
hash: ebcfcd12a14b8a544313725296c7f94abd183d7d3b50d6dacdb113368ccbbc50
word_count: 1414
status: unread
added_by: sweep.py
---

[feed snippet]
An Adaptive Representation Learning Framework for sEMG-Based Movement Intent Detection in Upper Limb Rehabilitation&nbsp;&nbsp;alphaXiv

[page text]
Abstract
Stroke is a leading cause of long-term motor disability, often limiting a patient’s ability to perform essential upper-limb movements needed for daily activities. Using an arm-based exoskeleton may be beneficial in the rehabilitation process in regaining functionality. However, existing systems remain prohibitively expensive, mechanically complex, or insufficiently adaptive to user intent and physiological state. Surface electromyography, or sEMG, provides a non-invasive way to capture muscle activation associated with intended motion. We introduce a novel supervised contrastive representation learning framework for sEMG-based upper-limb movement intent classification that can be integrated into an assistive rehabilitation framework. The proposed approach learns an embedding space using contrastive loss and classifies the learned representations using an RBF-SVM. Model performance was evaluated using Leave-One-Subject-Out validation to measure generalization to unseen users using few-shot personalization. The proposed model was compared against vanilla RBF-SVM and convolutional Bi-GRU + RBF-SVM baseline models using accuracy, macro-F1, ROC-AUC, con fusion matrices, and movement-level performance metrics. Results show that the proposed model improves cross-subject movement classification compared with baseline approaches. In zero-shot evaluation the proposed model achieved an average accuracy of 47.5%, compared with 43.7% and 42.1% for the Conv1D-BiGRU + RBF-SVM and vanilla RBF-SVM baselines, respectively. With 20-shot calibration, the proposed model achieved an average accuracy and macro-F1 of 84.6%, with relative improvements of 60.8% and 11.3% for accuracy and 65.2% and 11.7% for macro-F1 compared to the Conv1D-BiGRU + RBF-SVM and vanilla RBF-SVM baselines, respectively.

The proposed model also achieved a macro-average AUC of 0.961 and an elbow flexion-specific AUC of 0.988.
[p
16
]
 Connecting this movement classification to future kinematic prediction, a ridge regression model was trained and evaluated to reduce acceleration RMSE from 862.9 to 655.9 and gyro RMSE to from 18.87 to 13.11, which is about a 24% reduction in acceleration RMSE and 30.5% reduction in gyro RMSE compared with the persistence baseline.
View Paper
PDF
1
Save
Cite
AI Overview
Copy
Edit
An arm exoskeleton that helps a user move has to know which movement the user intends. One signal source is surface electromyography (sEMG): electrical activity measured at the skin that reflects muscle activation. The trouble is that the same movement produces different sEMG patterns in different people, so a model trained on others may misread a new wearer. The paper's opening figure shows this for elbow flexion, with raw signals and amplitude envelopes from three subjects that look visibly different.
[p
2
]

The authors' response has two parts. They train an encoder so that windows of muscle signal from the same movement land close together and windows from different movements land apart. Then they adapt to a new person with a small number of that person's labeled examples. In held-out-subject tests on healthy adults, this performed better than the compared baselines, especially after calibration. It is a classification result, not a demonstration of real-time assistance or of better outcomes for stroke survivors.

Three consecutive 200-sample windows of elbow-flexion sEMG from subjects 3, 7, and 12 (pale-blue raw signal, dark-green amplitude envelope). Even for the same movement, the traces differ across people. Data come from ULTRA-MoCap.

From signal to movement representation

The data come from the public ULTRA-MoCap dataset: 200-sample windows from six sEMG channels, labeled with one of five movements (Arm Swing, Crossbody Reach, Elbow Flexion, Shoulder/Elbow Rotation, Overhead Reach). In all there are 6,181 windows from 13 healthy subjects.
[p
4
]
 Normalization uses statistics from the training subjects only, so nothing about the held-out person leaks in.
[p
8
]

The representation is learned with supervised contrastive learning, an idea introduced by Khosla et al. for image classification (
Supervised Contrastive Learning
). It pulls same-label examples together and pushes different-label examples apart. Here the authors apply it to sEMG. Each labeled window is augmented into two slightly varied views, for example by adding small noise, scaling amplitude, shifting in time, or masking part of the window. Both views pass through an encoder, and normalized projections are compared within a batch so that windows sharing a movement label are drawn together.
[p
7
]

Once the encoder is trained, it is frozen. Its 128-dimensional window representations feed an RBF support-vector machine (SVM), a classifier that learns boundaries between classes, which makes the final movement decision.
[p
8
]

Personalization uses labeled windows from the new subject. One "shot" is one window per class, so 20-shot means 20 windows for each of the five classes, 100 in total, randomly selected and repeated across different splits.
[p
10
]
 The paper's description here does not specify which model components are updated by calibration.

What the held-out-subject test shows

The evaluation is leave-one-subject-out (LOSO): train on the other subjects, test on the held-out one, and repeat across the 13 subjects. Zero-shot means no calibration windows from the held-out person, although the model is still trained on the other subjects. Accuracy is the fraction of correct predictions; macro-F1 averages the five per-class F1 scores with equal weight, so each movement counts the same regardless of how common it is.
[p
19
]

With 20-shot calibration, the proposed SupCon + RBF-SVM reaches 84.6% average accuracy and 0.846 macro-F1. A Conv1D-BiGRU + RBF-SVM baseline reaches 52.6% and 0.512, and an RBF-SVM on engineered features reaches 76.0% and 0.757.
[p
12
]
[p
16
]
 That is roughly a 60.8% relative accuracy gain over the Conv1D-BiGRU baseline and 11.3% over the feature-engineered SVM, with macro-F1 gains of about 65.2% and 11.7%.

Average held-out-subject accuracy for three pipelines at zero, 5, 10, and 20 shots. The proposed pipeline rises from 0.475 to 0.846; the feature-engineered SVM also improves substantially (0.421 to 0.760), while the Conv1D-BiGRU hybrid moves from 0.437 to 0.526.

Calibration helps every pipeline, and the feature-engineered baseline gains a lot from it too. At zero shot the three are close: 47.5% for the proposed model, 43.7% for the Conv1D-BiGRU hybrid, and 42.1% for the feature-engineered SVM.
[p
12
]
 The advantage of the proposed model appears mainly once a person's labeled examples are available.

Performance also varies by movement. At 20 shots, per-class F1 is 0.924 for elbow flexion, which the authors identify as the easiest class, and 0.761 for overhead reach, the hardest.
[p
15
]

One caution on interpretation: the comparison does not isolate the contrastive loss as the cause. There is no ablation holding the encoder and calibration procedure fixed while swapping the objective, and the baselines differ in input representation and model components. The result supports a stronger tested pipeline, not the claim that the loss alone produced the gain. The Conv1D-BiGRU baseline is inspired by the classifier in the 
ULTRA-MoCap dataset paper
, and it should not be assumed to reproduce that paper's experiment exactly.

From benchmark to rehabilitation

Grouping examples by movement label and then calibrating on a few of a new user's labeled windows looks like a plausible way to handle between-person variability, and it improved classification on held-out healthy subjects relative to the two baselines. The subjects were 13 healthy adults aged 20–28, with no stroke patients and no exoskeleton in the loop.
[p
5
]
 Each new user still needs labeled calibration data, and more calibration windows leave fewer for evaluation, which is why the authors did not use a 20%-of-data calibration setting.
[p
10
]
 Performance remains subject-dependent as well.
[p
18
]
 Whether a small calibration set is enough for reliable control in people recovering from stroke is the open question the authors point toward.
Audio
0:00
Show full transcript
Similar papers
Koopman-driven grip force prediction through EMG sensing
15 Jul 2026
Mitigating the Impact of Electrode Shift on Classification Performance in Electromyography-Based Motion Prediction Using Sliding-Window Normalization
07 May 2025
EMG-based Control Strategies of a Supernumerary Robotic Hand for the Rehabilitation of Sub-Acute Stroke Patients: Proof of Concept
20 Dec 2023
Upper-Limb Rehabilitation with a Dual-Mode Individualized Exoskeleton Robot: A Generative-Model-Based Solution
05 Sep 2024
Transformer-Based Trajectory Prescription for sEMG-Optimizing Robot-Mediated Rehabilitation
05 Nov 2026
Show more
Show less
SoftPINCH: EMG-Driven Soft Exoskeleton Assistance for Finger Flexion and Grasping
03 Jun 2026
Physics-Embedded Neural Networks for sEMG-based Continuous Motion Estimation
17 Jun 2025
SPECTRE: Spectral Pre-training Embeddings with Cylindrical Temporal Rotary Position Encoding for Fine-Grained sEMG-Based Movement Decoding
27 Dec 2025
Long-Term Upper-Limb Prosthesis Myocontrol via High-Density sEMG and Incremental Learning
20 Dec 2024
Enhancing Robustness of Asynchronous EEG-Based Movement Prediction using Classifier Ensembles
07 Jan 2026
Discussion
Comment
