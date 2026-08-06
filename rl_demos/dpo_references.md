# DPO Paper — Reference Guide

All **51** references cited in *Direct Preference Optimization: Your Language Model is Secretly a Reward Model* (Rafailov et al., 2023 — [arXiv:2305.18290](https://arxiv.org/abs/2305.18290)).

Two numbers per entry:

- **#** — the order this reference **first appears** in the paper's body text (abstract → intro → related work → theory → experiments → discussion). Read top to bottom and you'll hit them in this order.
- **[N]** — the paper's **own bracket citation number**, exactly as printed in the PDF and its bibliography. Ctrl+F for `[N]` to match against the original paper.

Numbers were extracted directly from the published arXiv PDF (27-page version), so `[N]` matches what you're reading.

Note on "arXiv": pronounced "archive" — the X stands in for the Greek letter chi (χ).

**Housekeeping:**
- **#2 and #10 are the same paper** (GPT-3), listed twice in DPO's own bibliography as `[7]` and `[6]` — a citation-manager slip, not two different works.
- Citation counts in "Significance" are approximate (Semantic Scholar/ACM where verifiable), meant as rough signal of impact, and likely higher by now (2026).

**Suggested starting points:** `[5]` Bradley-Terry (#8) plus `[32]`/`[23]` Plackett-Luce (#34/#35) are the actual math DPO's loss is built on. `[17]`/`[18]` (#36/#37) are where the KL-constrained objective in Equation (3) comes from — the equation DPO's whole derivation starts from.

## Quick-scan table

| # | [N] | Title | Authors, Year | Link | Venue |
|---|---|---|---|---|---|
| 1 | [11] | PaLM: Scaling Language Modeling with Pathways | Chowdhery et al., 2022 | [arxiv:2204.02311](https://arxiv.org/abs/2204.02311) | arXiv preprint (later published in JMLR 2023) |
| 2 | [7] | Language Models are Few-Shot Learners (GPT-3) | Brown et al., 2020 | [arxiv:2005.14165](https://arxiv.org/abs/2005.14165) | NeurIPS 2020 |
| 3 | [42] | LLaMA: Open and Efficient Foundation Language Models | Touvron et al., 2023 | [arxiv:2302.13971](https://arxiv.org/abs/2302.13971) | arXiv preprint (Meta AI technical report, unpublished at a conference) |
| 4 | [8] | Sparks of Artificial General Intelligence: Early experiments with GPT-4 | Bubeck et al., 2023 | [arxiv:2303.12712](https://arxiv.org/abs/2303.12712) | arXiv preprint (Microsoft Research report, unpublished at a conference) |
| 5 | [28] | Training language models to follow instructions with human feedback (InstructGPT) | Ouyang et al., 2022 | [arxiv:2203.02155](https://arxiv.org/abs/2203.02155) | NeurIPS 2022 |
| 6 | [12] | Deep Reinforcement Learning from Human Preferences | Christiano et al., 2017 | [arxiv:1706.03741](https://arxiv.org/abs/1706.03741) | NeurIPS 2017 |
| 7 | [2] | Constitutional AI: Harmlessness from AI Feedback | Bai et al., 2022 | [arxiv:2212.08073](https://arxiv.org/abs/2212.08073) | arXiv preprint (Anthropic technical report) |
| 8 | [5] | Rank Analysis of Incomplete Block Designs: I. The Method of Paired Comparisons | Bradley and Terry, 1952 | No arXiv version — see [official DOI link](https://doi.org/10.2307/2334029) (JSTOR/Biometrika) | Biometrika, 39(3/4), 1952 |
| 9 | [33] | Language Models are Unsupervised Multitask Learners (GPT-2) | Radford et al., 2019 | No arXiv version — see [official OpenAI PDF](https://cdn.openai.com/better-language-models/language_models_are_unsupervised_multitask_learners.pdf) (or the [GitHub repo](https://github.com/openai/gpt-2)) | OpenAI technical report (unpublished at a peer-reviewed venue) |
| 10 | [6] | Language Models are Few-Shot Learners (GPT-3) | Brown et al., 2020 | [arxiv:2005.14165](https://arxiv.org/abs/2005.14165) | NeurIPS 2020 |
| 11 | [27] | Efficient Large-Scale Language Model Training on GPU Clusters Using Megatron-LM | Narayanan et al., 2021 | [arxiv:2104.04473](https://arxiv.org/abs/2104.04473) | SC '21 (International Conference for High Performance Computing, Networking, Storage and Analysis); DOI: 10.1145/3458817.3476209 |
| 12 | [25] | Cross-Task Generalization via Natural Language Crowdsourcing Instructions | Mishra et al., 2022 | [arxiv:2104.08773](https://arxiv.org/abs/2104.08773) | ACL 2022 ([ACL Anthology](https://aclanthology.org/2022.acl-long.244)) |
| 13 | [38] | Multitask Prompted Training Enables Zero-Shot Task Generalization (T0) | Sanh et al., 2022 | [arxiv:2110.08207](https://arxiv.org/abs/2110.08207) (also on [OpenReview](https://openreview.net/forum?id=9Vrb9D0WI4)) | ICLR 2022 |
| 14 | [13] | Scaling Instruction-Finetuned Language Models (Flan) | Chung et al., 2022 | [arxiv:2210.11416](https://arxiv.org/abs/2210.11416) | arXiv preprint (later published in JMLR) |
| 15 | [41] | LaMDA: Language Models for Dialog Applications | Thoppilan et al., 2022 | [arxiv:2201.08239](https://arxiv.org/abs/2201.08239) | arXiv preprint (Google technical report) |
| 16 | [20] | Reliability and Learnability of Human Bandit Feedback for Sequence-to-Sequence Reinforcement Learning | Kreutzer et al., 2018 | [arxiv:1805.10627](https://arxiv.org/abs/1805.10627) | ACL 2018 ([ACL Anthology](https://aclanthology.org/P18-1165)) |
| 17 | [40] | Learning to Summarize from Human Feedback | Stiennon et al., 2020 (listed as 2022 in DPO's bibliography) | [arxiv:2009.01325](https://arxiv.org/abs/2009.01325) | NeurIPS 2020 (originally posted to arXiv in September 2020; DPO's bibliography lists the year as 2022, likely a citation-manager/versioning quirk rather than a different paper) |
| 18 | [51] | Fine-Tuning Language Models from Human Preferences | Ziegler et al., 2019 (rev. 2020) | [arxiv:1909.08593](https://arxiv.org/abs/1909.08593) | arXiv preprint (OpenAI technical report, unpublished at a conference) |
| 19 | [34] | Is Reinforcement Learning (Not) for Natural Language Processing? | Ramamurthy et al., 2023 | [arxiv:2210.01241](https://arxiv.org/abs/2210.01241) | ICLR 2023 |
| 20 | [47] | Simple Statistical Gradient-Following Algorithms for Connectionist Reinforcement Learning | Williams, 1992 | No arXiv version — see [official link (Springer, DOI: 10.1007/BF00992696)](https://link.springer.com/article/10.1007/BF00992696) | Machine Learning journal, 1992 |
| 21 | [39] | Proximal Policy Optimization Algorithms | Schulman et al., 2017 | [arxiv:1707.06347](https://arxiv.org/abs/1707.06347) | arXiv preprint (OpenAI technical report, unpublished at a conference) |
| 22 | [35] | Sequence Level Training with Recurrent Neural Networks | Ranzato et al., 2015 | [arxiv:1511.06732](https://arxiv.org/abs/1511.06732) | arXiv preprint 2015 (later published at ICLR 2016; known as "MIXER") |
| 23 | [29] | A Deep Reinforced Model for Abstractive Summarization | Paulus et al., 2018 | [arxiv:1705.04304](https://arxiv.org/abs/1705.04304) | ICLR 2018 |
| 24 | [48] | Learning to Extract Coherent Summary via Deep Reinforcement Learning | Wu and Hu, 2018 | [arxiv:1804.07036](https://arxiv.org/abs/1804.07036) | AAAI 2018 |
| 25 | [21] | Learning Dynamic Robot-to-Human Object Handover from Human Feedback | Kupcsik et al., 2018 | [arxiv:1603.06390](https://arxiv.org/abs/1603.06390) | Springer book chapter (Robotics Research / ISRR proceedings), 2018 |
| 26 | [50] | The K-armed Dueling Bandits Problem | Yue et al., 2012 | No arXiv version — see [official link (ScienceDirect / JCSS)](https://www.sciencedirect.com/science/article/pii/S0022000012000281) *(a free author preprint of the earlier COLT'09 conference version is also available via [Cornell](https://www.cs.cornell.edu/people/tj/publications/YueEtAl10_preprint.pdf))* | Journal of Computer and System Sciences, 2012 (journal version of a COLT 2009 paper) |
| 27 | [14] | Contextual Dueling Bandits | Dudík et al., 2015 | [arxiv:1502.06362](https://arxiv.org/abs/1502.06362) | COLT 2015 (PMLR v40) |
| 28 | [49] | Human Preferences as Dueling Bandits | Yan et al., 2022 | [arxiv:2204.10362](https://arxiv.org/abs/2204.10362) | SIGIR 2022 |
| 29 | [9] | Preference-Based Reinforcement Learning: Evolutionary Direct Policy Search Using a Preference-Based Racing Algorithm | Busa-Fekete et al., 2014 | No arXiv version — see [official link (Springer, DOI: 10.1007/s10994-014-5458-8)](https://link.springer.com/article/10.1007/s10994-014-5458-8) *(open-access preprint also available via [HAL](https://inria.hal.science/hal-01079370))* | Machine Learning journal, 2014 |
| 30 | [37] | Dueling RL: Reinforcement Learning with Trajectory Preferences | Saha et al., 2023 | [arxiv:2111.04850](https://arxiv.org/abs/2111.04850) | AISTATS 2023 (PMLR v206) |
| 31 | [16] | Learning Trajectory Preferences for Manipulators via Iterative Improvement | Jain et al., 2013 | [arxiv:1306.6294](https://arxiv.org/abs/1306.6294) | NeurIPS (NIPS) 2013 |
| 32 | [36] | Active Preference-Based Learning of Reward Functions | Sadigh et al., 2017 | No arXiv version — see [official link (RSS proceedings)](http://www.roboticsproceedings.org/rss13/p53.html) | Robotics: Science and Systems (RSS) XIII, 2017 |
| 33 | [1] | Training a Helpful and Harmless Assistant with Reinforcement Learning from Human Feedback | Bai et al., 2022a | [arxiv:2204.05862](https://arxiv.org/abs/2204.05862) | arXiv preprint (Anthropic technical report, unpublished at a conference) |
| 34 | [32] | The Analysis of Permutations | Plackett, 1975 | No arXiv version — see [official link (Wiley/JSTOR, DOI)](https://doi.org/10.2307/2346567) | Journal of the Royal Statistical Society, Series C (Applied Statistics), 1975 |
| 35 | [23] | Individual Choice Behavior: A Theoretical Analysis | Luce, 2012 (orig. 1959) | No arXiv version — original Wiley 1959 edition / [Courier Dover reprint, 2012](https://store.doverpublications.com/products/9780486441367) | Book (Wiley, 1959; Dover/Courier Corporation reprint, 2012) |
| 36 | [17] | Sequence Tutor: Conservative Fine-Tuning of Sequence Generation Models with KL-control | Jaques et al., 2017 | [arxiv:1611.02796](https://arxiv.org/abs/1611.02796) (also [PMLR v70](https://proceedings.mlr.press/v70/jaques17a.html)) | ICML 2017 (PMLR v70, pages 1645–1654) |
| 37 | [18] | Human-centric Dialog Training via Offline Reinforcement Learning | Jaques et al., 2020 | [arxiv:2010.05848](https://arxiv.org/abs/2010.05848) | EMNLP 2020 (long paper) |
| 38 | [31] | Reinforcement learning by reward-weighted regression for operational space control | Peters and Schaal, 2007 | No arXiv version — see [official link (ACM Digital Library)](https://doi.org/10.1145/1273496.1273590) | ICML 2007 |
| 39 | [30] | Advantage-Weighted Regression: Simple and Scalable Off-Policy Reinforcement Learning | Peng et al., 2019 | [arxiv:1910.00177](https://arxiv.org/abs/1910.00177) | arXiv preprint, 2019 |
| 40 | [19] | On reinforcement learning and distribution matching for fine-tuning language models with no catastrophic forgetting | Korbak et al., 2022 | [arxiv:2206.00761](https://arxiv.org/abs/2206.00761) | NeurIPS 2022 |
| 41 | [15] | Aligning Language Models with Preferences through f-Divergence Minimization | Go et al., 2023 | [arxiv:2302.08215](https://arxiv.org/abs/2302.08215) | ICML 2023 |
| 42 | [4] | Generalized Results for the Existence and Consistency of the MLE in the Bradley-Terry-Luce Model | Bong and Rinaldo, 2022 | [arxiv:2110.11487](https://arxiv.org/abs/2110.11487) | ICML 2022 (Oral presentation) |
| 43 | [22] | Reinforcement Learning and Control as Probabilistic Inference: Tutorial and Review | Levine, 2018 | [arxiv:1805.00909](https://arxiv.org/abs/1805.00909) | arXiv tutorial/review, 2018 |
| 44 | [24] | Learning Word Vectors for Sentiment Analysis | Maas et al., 2011 | No arXiv version — see [official link (ACL Anthology)](http://www.aclweb.org/anthology/P11-1015) | ACL 2011 |
| 45 | [43] | TL;DR: Mining Reddit to Learn Automatic Summarization | Völske et al., 2017 | No arXiv version — see [official link (ACL Anthology)](https://aclanthology.org/W17-4508) | Workshop on New Frontiers in Summarization (EMNLP), 2017 |
| 46 | [44] | CarperAI/trlx: v0.6.0 | von Werra et al., 2023 | No arXiv version — [Zenodo software release](https://doi.org/10.5281/zenodo.7790115) / [GitHub repository](https://github.com/CarperAI/trlx) | Software release (Zenodo-archived GitHub repository) |
| 47 | [10] | Exploring the Use of Large Language Models for Reference-Free Text Quality Evaluation: A Preliminary Empirical Study | Chen et al., 2023 | [arxiv:2304.00723](https://arxiv.org/abs/2304.00723) | arXiv preprint, 2023 |
| 48 | [45] | GPT-J-6B: A 6 Billion Parameter Autoregressive Language Model | Wang and Komatsuzaki, 2021 | No arXiv version — [official link (GitHub repository, mesh-transformer-jax)](https://github.com/kingoflolz/mesh-transformer-jax) | GitHub repository / open-source model release, May 2021 |
| 49 | [3] | Pythia: A Suite for Analyzing Large Language Models Across Training and Scaling | Biderman et al., 2023 | [arxiv:2304.01373](https://arxiv.org/abs/2304.01373) | ICML 2023 |
| 50 | [46] | Neural Text Generation with Unlikelihood Training | Welleck et al., 2019 | [arxiv:1908.04319](https://arxiv.org/abs/1908.04319) | arXiv preprint, 2019 (later ICLR 2020) |
| 51 | [26] | Abstractive Text Summarization Using Sequence-to-Sequence RNNs and Beyond | Nallapati et al., 2016 | [arxiv:1602.06023](https://arxiv.org/abs/1602.06023) (also on [ACL Anthology](https://aclanthology.org/K16-1028)) | CoNLL 2016 |

---

## Full entries

### 1. [11] PaLM: Scaling Language Modeling with Pathways — Chowdhery et al., 2022
- **Link:** [arxiv:2204.02311](https://arxiv.org/abs/2204.02311)
- **Venue:** arXiv preprint (later published in JMLR 2023)
- **Background:** Google introduces PaLM, a 540-billion-parameter dense transformer trained across thousands of TPU chips using the new "Pathways" system. The paper shows that simply continuing to scale up model size keeps unlocking new abilities (especially multi-step reasoning), sometimes producing sudden jumps in performance rather than smooth improvement.
- **Relevance to DPO:** Cited in the opening line of DPO as one of the examples of very large self-supervised language models that absorb broad world knowledge and capabilities purely from unlabeled text — the starting point that then needs to be "steered" precisely, which is the problem RLHF/DPO addresses.
- **Significance:** One of Google's flagship scaling papers; reported around 7,000+ citations on Semantic Scholar (approximate, likely higher now). Directly preceded PaLM 2 and the instruction-tuned Flan-PaLM model.

### 2. [7] Language Models are Few-Shot Learners (GPT-3) — Brown et al., 2020
- **Link:** [arxiv:2005.14165](https://arxiv.org/abs/2005.14165)
- **Venue:** NeurIPS 2020
- **Background:** Introduces GPT-3, a 175-billion-parameter language model, and shows it can perform new tasks from just a handful of examples given in the prompt ("in-context learning"), with no gradient updates or fine-tuning needed.
- **Relevance to DPO:** Cited alongside PaLM and LLaMA as evidence for how capable today's large pretrained language models are, motivating DPO's framing that the hard remaining problem is not raw capability but selecting/steering desired behaviors from that capability.
- **Significance:** One of the most famous papers in modern AI; citation-count snapshots vary wildly by source (roughly 2,000–20,000+ depending on when/where measured) — genuinely one of the highest-cited deep learning papers of the decade. This is the GPT-3 paper.

### 3. [42] LLaMA: Open and Efficient Foundation Language Models — Touvron et al., 2023
- **Link:** [arxiv:2302.13971](https://arxiv.org/abs/2302.13971)
- **Venue:** arXiv preprint (Meta AI technical report, unpublished at a conference)
- **Background:** Meta releases a family of smaller (7B–65B parameter) but openly-available foundation models trained only on publicly available data, showing they can match or beat much larger closed models like GPT-3 on many benchmarks.
- **Relevance to DPO:** Cited as another example of the current generation of large pretrained LMs whose broad pretrained knowledge motivates the need for a fine-tuning/alignment step; LLaMA-family models also became the common open base model used throughout the RLHF/DPO research community shortly after this paper.
- **Significance:** Catalyzed the entire open-source LLM ecosystem (Alpaca, Vicuna, and countless fine-tunes); citation figures found across sources range roughly 6,700–17,000+ (inconsistent/likely stale, true count is almost certainly higher by 2026).

### 4. [8] Sparks of Artificial General Intelligence: Early experiments with GPT-4 — Bubeck et al., 2023
- **Link:** [arxiv:2303.12712](https://arxiv.org/abs/2303.12712)
- **Venue:** arXiv preprint (Microsoft Research report, unpublished at a conference)
- **Background:** A team at Microsoft Research probes an early version of GPT-4 with a wide range of qualitative tests (math, coding, medicine, law, psychology) and argues its abilities go well beyond narrow next-word prediction, showing "sparks" of general-purpose reasoning.
- **Relevance to DPO:** Cited as further evidence of how far unsupervised pretraining alone has pushed model capability, reinforcing DPO's motivating claim that the central open problem is precisely controlling/aligning this capability rather than growing it further.
- **Significance:** One of the most discussed and debated papers of 2023 (criticized by some for its informal, non-benchmark methodology); reported around 3,700+ citations on Semantic Scholar (approximate).

### 5. [28] Training language models to follow instructions with human feedback (InstructGPT) — Ouyang et al., 2022
- **Link:** [arxiv:2203.02155](https://arxiv.org/abs/2203.02155)
- **Venue:** NeurIPS 2022
- **Background:** OpenAI describes a three-stage recipe for making GPT-3 more helpful: supervised fine-tuning on human demonstrations, training a reward model from human comparisons of model outputs, and then using reinforcement learning (PPO) against that reward model. Human raters strongly preferred the resulting model's outputs over the original, much larger, non-aligned GPT-3.
- **Relevance to DPO:** This is the paper defining the standard RLHF pipeline that DPO's entire premise is built around replacing — DPO repeatedly frames itself as achieving InstructGPT-style alignment without the reward-model-plus-PPO machinery.
- **Significance:** This is the InstructGPT paper, the direct basis of ChatGPT's original training pipeline — arguably the single most consequential alignment paper of the current LLM era.

### 6. [12] Deep Reinforcement Learning from Human Preferences — Christiano et al., 2017
- **Link:** [arxiv:1706.03741](https://arxiv.org/abs/1706.03741)
- **Venue:** NeurIPS 2017
- **Background:** Shows that instead of hand-designing a reward function, you can have humans simply compare pairs of short video clips of an agent's behavior ("this one is better than that one"), fit a reward model to those preferences, and train a reinforcement-learning policy against it — demonstrated on Atari games and simulated robotics.
- **Relevance to DPO:** This is the foundational paper that established the "learn-a-reward-model-from-pairwise-human-preferences, then optimize with RL" paradigm — the direct ancestor of the RLHF pipeline that InstructGPT applied to language models and that DPO's derivation starts from.
- **Significance:** A foundational RLHF paper from OpenAI/DeepMind researchers (including Christiano and Amodei); reported around 4,300 citations on Semantic Scholar (approximate) — widely regarded as the origin point of modern "RL from human feedback."

### 7. [2] Constitutional AI: Harmlessness from AI Feedback — Bai et al., 2022
- **Link:** [arxiv:2212.08073](https://arxiv.org/abs/2212.08073)
- **Venue:** arXiv preprint (Anthropic technical report)
- **Background:** Anthropic has a model critique and revise its own responses according to a small written set of principles (a "constitution"), then trains a preference model using AI-generated (rather than purely human-generated) preference labels for harmlessness, reducing the need for humans to label harmful content directly.
- **Relevance to DPO:** Cited as related recent work in the RLHF/preference-based alignment landscape that DPO situates itself within — an example of how preference labels for the RLHF-style pipeline can come from AI feedback rather than only human feedback.
- **Significance:** Introduced "RLAIF" (RL from AI Feedback) and underlies Anthropic's approach to training Claude; one source reported roughly 835 citations at time of a past snapshot (likely substantially higher by 2026, unverified current count).

### 8. [5] Rank Analysis of Incomplete Block Designs: I. The Method of Paired Comparisons — Bradley and Terry, 1952
- **Link:** No arXiv version — see [official DOI link](https://doi.org/10.2307/2334029) (JSTOR/Biometrika)
- **Venue:** Biometrika, 39(3/4), 1952
- **Background:** A classical statistics paper that proposes a simple probabilistic model for the outcome of pairwise comparisons (e.g., which of two treatments, teams, or items "wins"): each item gets a latent "strength" score, and the probability item A beats item B is a simple function (logistic-style) of the difference in their strengths.
- **Relevance to DPO:** This is the direct mathematical building block of DPO's loss function — DPO models human preference probabilities between two responses using exactly this Bradley-Terry framework, then shows the RLHF reward-modeling objective built on it can be re-expressed as a closed-form loss over the policy itself.
- **Significance:** A 1952 statistics paper that predates modern ML by decades — nearly every modern RLHF and DPO-style preference loss traces back to this model. Citation counts vary substantially by database (reported anywhere from roughly 1,500 to 3,600+, reflecting inconsistent indexing of very old papers) but it is unambiguously a foundational, frequently-cited result in the statistics of paired comparisons.

### 9. [33] Language Models are Unsupervised Multitask Learners (GPT-2) — Radford et al., 2019
- **Link:** No arXiv version — see [official OpenAI PDF](https://cdn.openai.com/better-language-models/language_models_are_unsupervised_multitask_learners.pdf) (or the [GitHub repo](https://github.com/openai/gpt-2))
- **Venue:** OpenAI technical report (unpublished at a peer-reviewed venue)
- **Background:** Introduces GPT-2, showing that a single large transformer trained only to predict the next word on a large, diverse web-text corpus can perform many different NLP tasks (translation, summarization, question answering) "zero-shot," with no task-specific training at all, just by being prompted appropriately.
- **Relevance to DPO:** Cited alongside GPT-3 as part of the lineage of large unsupervised pretrained language models establishing that broad, general capability emerges from next-token prediction alone — the raw capability that subsequent alignment techniques like RLHF and DPO are designed to steer.
- **Significance:** A landmark OpenAI paper that established the "scale up next-token prediction" paradigm underlying GPT-3, GPT-4, and beyond; notably, OpenAI initially withheld the full model citing misuse concerns, which was itself a widely discussed moment in AI policy.

### 10. [6] Language Models are Few-Shot Learners (GPT-3) — Brown et al., 2020
- **Link:** [arxiv:2005.14165](https://arxiv.org/abs/2005.14165)
- **Venue:** NeurIPS 2020
- **Background:** Same paper as reference #2 — GPT-3, the 175B-parameter model demonstrating strong few-shot, in-context learning without fine-tuning.
- **Relevance to DPO:** Duplicate bibliography entry — same paper as reference #2 (GPT-3). The DPO paper's bibliography lists it twice, once as "2020a" (via the NeurIPS proceedings URL) and once as "2020b" (plain citation), apparently a bibliography-management error rather than two distinct works.
- **Significance:** See #2 — same paper, same significance.

### 11. [27] Efficient Large-Scale Language Model Training on GPU Clusters Using Megatron-LM — Narayanan et al., 2021
- **Link:** [arxiv:2104.04473](https://arxiv.org/abs/2104.04473)
- **Venue:** SC '21 (International Conference for High Performance Computing, Networking, Storage and Analysis); DOI: 10.1145/3458817.3476209
- **Background:** A systems/engineering paper from NVIDIA showing how to combine three different kinds of parallelism (splitting layers across GPUs, splitting the model pipeline across GPUs, and splitting data across GPUs) to efficiently train language models with hundreds of billions to trillions of parameters across thousands of GPUs.
- **Relevance to DPO:** Cited as an example of the substantial infrastructure and engineering investment required just to train today's large language models at scale — part of DPO's framing of how complex and resource-intensive the existing large-model training/fine-tuning pipeline has become.
- **Significance:** A key infrastructure paper underlying the training of many production-scale LLMs (Megatron-LM and NeMo Megatron are widely used by NVIDIA, Microsoft, and others); highly influential in the "systems for ML" subfield.

### 12. [25] Cross-Task Generalization via Natural Language Crowdsourcing Instructions — Mishra et al., 2022
- **Link:** [arxiv:2104.08773](https://arxiv.org/abs/2104.08773)
- **Venue:** ACL 2022 ([ACL Anthology](https://aclanthology.org/2022.acl-long.244))
- **Background:** Proposes training a language model on many different tasks, each paired with the plain-English instructions that were originally written for human crowd-workers to perform that task, and shows the resulting model can generalize to brand-new tasks just by reading their instructions, without needing new examples.
- **Relevance to DPO:** Cited as part of the instruction-following/instruction-tuning line of research on getting language models to do what a natural-language instruction asks — background context for the broader problem of aligning model behavior with human intent that DPO's preference-based approach also addresses.
- **Significance:** An influential early instruction-tuning dataset/paper (introducing "Natural Instructions"), a direct predecessor to the larger "Super-NaturalInstructions" benchmark and part of the lineage leading to Flan-style instruction tuning.

### 13. [38] Multitask Prompted Training Enables Zero-Shot Task Generalization (T0) — Sanh et al., 2022
- **Link:** [arxiv:2110.08207](https://arxiv.org/abs/2110.08207) (also on [OpenReview](https://openreview.net/forum?id=9Vrb9D0WI4))
- **Venue:** ICLR 2022
- **Background:** A large, multi-institution collaboration (BigScience) fine-tunes a single model, T0, on a huge collection of tasks that have each been rewritten into natural-language prompt form, and shows it generalizes well to completely unseen tasks and prompt phrasings — often matching or beating models over 10x larger.
- **Relevance to DPO:** Cited as another instance of the instruction/prompt-based multitask fine-tuning literature that shapes how language models are adapted to follow human-specified tasks, part of the related-work landscape DPO situates its preference-based fine-tuning approach within.
- **Significance:** A prominent BigScience-affiliated paper and one of the clearest early demonstrations that instruction-style multitask fine-tuning, not just scale, drives strong zero-shot generalization — directly influenced later work like Flan-T5 and InstructGPT-style tuning.

### 14. [13] Scaling Instruction-Finetuned Language Models (Flan) — Chung et al., 2022
- **Link:** [arxiv:2210.11416](https://arxiv.org/abs/2210.11416)
- **Venue:** arXiv preprint (later published in JMLR)
- **Background:** Google shows that fine-tuning language models — across many model sizes and families, up to the 540B-parameter PaLM — on a very large and diverse collection of instruction-phrased tasks (1,800+ tasks) substantially improves zero-shot and few-shot performance and general usability, producing the Flan-T5 and Flan-PaLM model families.
- **Relevance to DPO:** Cited as further evidence that instruction tuning is a key ingredient in making pretrained language models more useful and aligned with what users actually want — situating DPO's preference-optimization approach as building on, and going beyond, this earlier supervised-instruction-tuning line of work.
- **Significance:** A highly influential Google paper; the resulting Flan-T5 checkpoints became widely used, freely available strong baselines throughout the NLP research community.

### 15. [41] LaMDA: Language Models for Dialog Applications — Thoppilan et al., 2022
- **Link:** [arxiv:2201.08239](https://arxiv.org/abs/2201.08239)
- **Venue:** arXiv preprint (Google technical report)
- **Background:** Describes Google's LaMDA family of language models specialized for open-ended dialogue, fine-tuned and filtered to improve qualities like safety, sensibleness, and factual grounding in conversation, rather than just raw next-word prediction accuracy.
- **Relevance to DPO:** Cited as a real-world example of a deployed dialogue system that requires careful fine-tuning/alignment work beyond pretraining — supporting DPO's motivation that steering a base language model's behavior toward desirable qualities (helpfulness, safety, etc.) is a critical, distinct problem from pretraining.
- **Significance:** LaMDA powered Google's early conversational AI efforts (precursor to Bard); it became widely known outside ML circles after a Google engineer's widely-reported and broadly disputed claim that it was sentient.

### 16. [20] Reliability and Learnability of Human Bandit Feedback for Sequence-to-Sequence Reinforcement Learning — Kreutzer et al., 2018
- **Link:** [arxiv:1805.10627](https://arxiv.org/abs/1805.10627)
- **Venue:** ACL 2018 ([ACL Anthology](https://aclanthology.org/P18-1165))
- **Background:** Studies how trustworthy different kinds of human feedback are when used to train a machine translation system via reinforcement learning — comparing 5-point quality ratings against pairwise preference judgments, and measuring how consistent human raters are and how learnable each feedback type is as a training signal.
- **Relevance to DPO:** Cited as empirical evidence that human feedback signals are often noisy and that their reliability depends heavily on the feedback format — part of the motivation for preference comparisons (which both RLHF and DPO rely on) as a more robust feedback format than absolute ratings.
- **Significance:** A well-regarded, more specialized ACL paper within the human-in-the-loop machine translation community; useful grounding for why preference-based (pairwise) feedback, rather than absolute scoring, became the default choice in later RLHF/DPO work.

### 17. [40] Learning to Summarize from Human Feedback — Stiennon et al., 2020 (listed as 2022 in DPO's bibliography)
- **Link:** [arxiv:2009.01325](https://arxiv.org/abs/2009.01325)
- **Venue:** NeurIPS 2020 (originally posted to arXiv in September 2020; DPO's bibliography lists the year as 2022, likely a citation-manager/versioning quirk rather than a different paper)
- **Background:** OpenAI applies the reward-model-plus-PPO RLHF pipeline to the task of abstractive summarization: humans compare pairs of candidate summaries, a reward model is trained on those comparisons, and a policy is optimized against it — producing summaries that human judges preferred over both the supervised baseline and even human-written reference summaries.
- **Relevance to DPO:** This is one of the two central empirical precedents (alongside InstructGPT) for the standard RLHF pipeline that DPO proposes to replace; DPO's own experiments directly use this paper's TL;DR summarization task/dataset as one of its main evaluation settings for comparing DPO against PPO-based RLHF.
- **Significance:** A highly influential OpenAI RLHF paper and a direct methodological predecessor to InstructGPT; its summarization benchmark became a standard testbed still used by DPO and much subsequent RLHF/preference-optimization research.

### 18. [51] Fine-Tuning Language Models from Human Preferences — Ziegler et al., 2019 (rev. 2020)
- **Link:** [arxiv:1909.08593](https://arxiv.org/abs/1909.08593)
- **Venue:** arXiv preprint (OpenAI technical report, unpublished at a conference)
- **Background:** This paper lays out the now-standard recipe for steering a language model with human feedback: collect human comparisons between pairs of model outputs, train a reward model to predict which output people prefer, then fine-tune the language model with RL against that reward model. It demonstrates the approach on sentiment-controlled text continuation and summarization.
- **Relevance to DPO:** This is the paper that established the three-stage RLHF pipeline (supervised fine-tune → reward model → RL/PPO) that DPO's entire contribution is to replace with a single, simpler loss function.
- **Significance:** A direct ancestor of InstructGPT/ChatGPT-style RLHF; its accompanying code (`openai/lm-human-preferences`) fed into later OpenAI alignment work. Widely cited (aggregators like Semantic Scholar report roughly 1,000–1,300+ citations, though exact counts vary by snapshot).

### 19. [34] Is Reinforcement Learning (Not) for Natural Language Processing? — Ramamurthy et al., 2023
- **Link:** [arxiv:2210.01241](https://arxiv.org/abs/2210.01241)
- **Venue:** ICLR 2023
- **Background:** The authors build RL4LMs, an open benchmark and library for applying RL algorithms to text-generation tasks, and systematically test whether RL (e.g., PPO) actually improves language generation compared to supervised fine-tuning. They find RL can help but is often unstable and highly sensitive to implementation details.
- **Relevance to DPO:** DPO cites this as evidence that the RL step of RLHF is practically difficult and finicky to get right — part of the motivation for a method (DPO) that avoids running RL at all.
- **Significance:** A widely used benchmark/library in the RL-for-NLP community; a useful empirical companion to DPO's claim that RL fine-tuning is complex and unstable.

### 20. [47] Simple Statistical Gradient-Following Algorithms for Connectionist Reinforcement Learning — Williams, 1992
- **Link:** No arXiv version — see [official link (Springer, DOI: 10.1007/BF00992696)](https://link.springer.com/article/10.1007/BF00992696)
- **Venue:** Machine Learning journal, 1992
- **Background:** This classic paper introduces REINFORCE, the foundational method for estimating how to adjust a policy's parameters to increase expected reward when you can only sample actions and observe outcomes — not differentiate through the reward directly. It's one of the first papers most RL researchers ever read.
- **Relevance to DPO:** DPO's derivation discusses the policy-gradient (REINFORCE-style) machinery that the RL step of RLHF relies on to optimize the KL-constrained reward objective; this paper is the classical mathematical basis for that machinery.
- **Significance:** One of the most cited papers in all of reinforcement learning — aggregators such as Semantic Scholar/SciSpace report roughly 10,000 citations. REINFORCE remains foundational to modern deep RL and RLHF.

### 21. [39] Proximal Policy Optimization Algorithms — Schulman et al., 2017
- **Link:** [arxiv:1707.06347](https://arxiv.org/abs/1707.06347)
- **Venue:** arXiv preprint (OpenAI technical report, unpublished at a conference)
- **Background:** PPO introduces a simple, stable way to do policy-gradient RL by "clipping" the update so the new policy can't move too far from the old one in a single step. It replaced earlier, harder-to-tune trust-region methods as the practical default RL algorithm.
- **Relevance to DPO:** PPO is the specific RL algorithm used in the "RL step" of standard RLHF pipelines, including InstructGPT and ChatGPT. DPO's core pitch is that it reaches the same optimal policy RLHF-with-PPO would reach, but via one supervised loss instead of running PPO — making this PPO paper DPO's primary baseline/target for replacement.
- **Significance:** Extremely influential; the standard RL algorithm behind most RLHF pipelines including ChatGPT's. Citation aggregators report it in the tens of thousands (e.g., one Semantic Scholar snapshot showed roughly 24,000 citations, though exact figures vary by source and date).

### 22. [35] Sequence Level Training with Recurrent Neural Networks — Ranzato et al., 2015
- **Link:** [arxiv:1511.06732](https://arxiv.org/abs/1511.06732)
- **Venue:** arXiv preprint 2015 (later published at ICLR 2016; known as "MIXER")
- **Background:** This paper addresses the mismatch between how sequence models are trained (predict the next word given the true previous words) and how they're actually used (generate the whole sequence from scratch, so small errors compound). It proposes training directly against sequence-level metrics like BLEU/ROUGE using an RL-style objective.
- **Relevance to DPO:** Cited as an early example of using RL techniques to fine-tune text generation directly against a task metric — part of DPO's lineage of "RL applied to NLP" precedents that set up the broader RLHF story.
- **Significance:** An early and influential attempt to bring RL into neural sequence generation, predating the recent RLHF-for-LLMs wave by several years.

### 23. [29] A Deep Reinforced Model for Abstractive Summarization — Paulus et al., 2018
- **Link:** [arxiv:1705.04304](https://arxiv.org/abs/1705.04304)
- **Venue:** ICLR 2018
- **Background:** This Salesforce Research paper combines standard supervised training with an RL objective that directly rewards good ROUGE scores, plus a novel "intra-attention" mechanism to reduce repetitive phrases in generated summaries — producing summaries that score well and read more naturally than pure RL training alone.
- **Relevance to DPO:** Grouped with Ranzato et al. and Wu & Hu as further evidence of RL being used to fine-tune generation models directly against task metrics — part of DPO's broader survey of RL-for-NLG precedents.
- **Significance:** A well-known summarization paper that helped popularize RL fine-tuning for text-generation quality metrics.

### 24. [48] Learning to Extract Coherent Summary via Deep Reinforcement Learning — Wu and Hu, 2018
- **Link:** [arxiv:1804.07036](https://arxiv.org/abs/1804.07036)
- **Venue:** AAAI 2018
- **Background:** This paper trains an extractive summarizer (one that selects existing sentences rather than generating new text) using RL, where the reward combines ROUGE score with a learned "coherence" model checking that selected sentences read smoothly together.
- **Relevance to DPO:** Another item in DPO's list of prior RL-for-text-generation work, reinforcing that RL-based fine-tuning of NLP models (of which RLHF is a special case) has a long history predating DPO.
- **Significance:** A recognized RL-for-summarization paper; more specialized and less foundational than the Ziegler or Schulman papers, but relevant supporting evidence for DPO's related-work framing.

### 25. [21] Learning Dynamic Robot-to-Human Object Handover from Human Feedback — Kupcsik et al., 2018
- **Link:** [arxiv:1603.06390](https://arxiv.org/abs/1603.06390)
- **Venue:** Springer book chapter (Robotics Research / ISRR proceedings), 2018
- **Background:** This robotics paper teaches a robot arm to hand objects (like water bottles) to people naturally and comfortably by learning from noisy human feedback about handover quality, framed as a contextual policy-search problem.
- **Relevance to DPO:** Cited as an example of preference/feedback-based learning applied outside language, in robotics — part of DPO's discussion situating preference-based learning as a broad paradigm spanning robotics and control, not just LLM alignment.
- **Significance:** A domain-specific robotics paper illustrating preference-based reward learning in physical human-robot interaction; a "breadth" citation rather than a core theoretical building block.

### 26. [50] The K-armed Dueling Bandits Problem — Yue et al., 2012
- **Link:** No arXiv version — see [official link (ScienceDirect / JCSS)](https://www.sciencedirect.com/science/article/pii/S0022000012000281) *(a free author preprint of the earlier COLT'09 conference version is also available via [Cornell](https://www.cs.cornell.edu/people/tj/publications/YueEtAl10_preprint.pdf))*
- **Venue:** Journal of Computer and System Sciences, 2012 (journal version of a COLT 2009 paper)
- **Background:** This paper formalizes the "dueling bandit" problem: a learner that never sees numeric rewards, only gets to compare two options at a time and learn which one is preferred, and must still find the best option efficiently. It provides algorithms and theoretical guarantees for this purely-comparison-based setting.
- **Relevance to DPO:** A foundational piece of "learning from pairwise preferences" theory; it's the starting point of the dueling-bandit/preference-based RL literature that DPO's theoretical section connects its Bradley-Terry-based approach to.
- **Significance:** The seminal dueling-bandits paper, spawning a substantial bandit/RL subfield. Per the Semantic Scholar citation graph API, this specific journal article has roughly 455 recorded citations (the related COLT 2009 conference paper is also separately cited by many works).

### 27. [14] Contextual Dueling Bandits — Dudík et al., 2015
- **Link:** [arxiv:1502.06362](https://arxiv.org/abs/1502.06362)
- **Venue:** COLT 2015 (PMLR v40)
- **Background:** This paper extends dueling bandits to settings with contextual side information, and introduces the "von Neumann winner" — a randomized strategy that ties or beats every other strategy on average — as a more broadly applicable solution concept than requiring one single best option that beats all others (a "Condorcet winner").
- **Relevance to DPO:** Part of the dueling-bandit theory lineage DPO's discussion of preference-based RL draws on when connecting its pairwise-preference (Bradley-Terry) modeling to the broader theory of learning from relative feedback.
- **Significance:** A well-regarded COLT (learning theory) paper that shaped how researchers formalize optimal policies under pairwise-preference feedback.

### 28. [49] Human Preferences as Dueling Bandits — Yan et al., 2022
- **Link:** [arxiv:2204.10362](https://arxiv.org/abs/2204.10362)
- **Venue:** SIGIR 2022
- **Background:** This information-retrieval paper studies how to efficiently collect human pairwise-preference judgments (e.g., "which search result is better") by modeling the judgment-collection process itself as a dueling bandit problem, and evaluates several dueling-bandit algorithms on real preference data.
- **Relevance to DPO:** A recent, applied bridge between dueling-bandit theory and real human preference collection — cited to show the framework remains practically relevant to gathering the kind of pairwise preference data DPO trains on.
- **Significance:** A recent, more applied SIGIR paper; less iconic than the earlier dueling-bandit theory papers but directly analogous to real-world preference-dataset construction.

### 29. [9] Preference-Based Reinforcement Learning: Evolutionary Direct Policy Search Using a Preference-Based Racing Algorithm — Busa-Fekete et al., 2014
- **Link:** No arXiv version — see [official link (Springer, DOI: 10.1007/s10994-014-5458-8)](https://link.springer.com/article/10.1007/s10994-014-5458-8) *(open-access preprint also available via [HAL](https://inria.hal.science/hal-01079370))*
- **Venue:** Machine Learning journal, 2014
- **Background:** This paper develops a policy-search RL method that never uses numeric rewards at all — it only ever asks "is policy A's rollout better than policy B's?" and combines evolutionary search with a statistical "racing" procedure that stops comparing early once confident of a winner.
- **Relevance to DPO:** Directly relevant prior work on preference-based reinforcement learning — RL that learns entirely from pairwise preferences instead of scalar rewards — the same general problem setting DPO addresses for language models.
- **Significance:** A key paper in the "preference-based RL" (PbRL) subfield that DPO connects to as the general problem class of which RLHF is a special case.

### 30. [37] Dueling RL: Reinforcement Learning with Trajectory Preferences — Saha et al., 2023
- **Link:** [arxiv:2111.04850](https://arxiv.org/abs/2111.04850)
- **Venue:** AISTATS 2023 (PMLR v206)
- **Background:** This theory paper studies RL where the agent only observes which of two whole trajectories a human/oracle prefers overall (not per-step numeric rewards), and provides algorithms with provable regret guarantees for learning good policies from this trajectory-level preference feedback.
- **Relevance to DPO:** A recent, closely related theoretical treatment of learning policies from trajectory-level preferences rather than rewards — part of the preference-based RL theory DPO cites to connect its language-model method to the broader general theory.
- **Significance:** A contemporary (2023) theoretical contribution showing preference-based RL theory was an active research area running in parallel with the RLHF-for-LLMs boom.

### 31. [16] Learning Trajectory Preferences for Manipulators via Iterative Improvement — Jain et al., 2013
- **Link:** [arxiv:1306.6294](https://arxiv.org/abs/1306.6294)
- **Venue:** NeurIPS (NIPS) 2013
- **Background:** This robotics paper teaches a robot arm good manipulation trajectories not from demonstrations of the ideal motion, but from a person repeatedly nudging the robot's currently proposed trajectory toward a slightly better one — a "co-active learning" style of feedback that's easier for people to give than a perfect demonstration or numeric score.
- **Relevance to DPO:** Another example (alongside Kupcsik and Sadigh) of learning behavior from relative human feedback rather than absolute rewards, applied in robotics — used by DPO to show this idea is well-established across many domains, not invented for language models.
- **Significance:** A recognized paper in robot learning from human feedback; illustrates that "learn from comparisons, not scores" long predates its recent popularity in LLM alignment.

### 32. [36] Active Preference-Based Learning of Reward Functions — Sadigh et al., 2017
- **Link:** No arXiv version — see [official link (RSS proceedings)](http://www.roboticsproceedings.org/rss13/p53.html)
- **Venue:** Robotics: Science and Systems (RSS) XIII, 2017
- **Background:** This paper has a robot actively choose which pair of trajectories to show a human for comparison, rather than passively collecting random comparisons, so it can learn the human's underlying reward function using fewer, more informative queries.
- **Relevance to DPO:** More prior work on learning behavior from human preference comparisons in control/robotics, reinforcing DPO's framing that comparison-based feedback is a general, well-studied way to communicate human intent — of which RLHF for language models is one instance.
- **Significance:** A well-known paper from a prominent Berkeley/Stanford robotics group (Sadigh, Dragan, Sastry, Seshia) in the human-robot interaction and reward-learning literature; helped popularize "actively" choosing which comparisons to query.

### 33. [1] Training a Helpful and Harmless Assistant with Reinforcement Learning from Human Feedback — Bai et al., 2022a
- **Link:** [arxiv:2204.05862](https://arxiv.org/abs/2204.05862)
- **Venue:** arXiv preprint (Anthropic technical report, unpublished at a conference)
- **Background:** This Anthropic paper applies the reward-model-plus-RLHF recipe at scale to train a chat assistant to be both helpful and harmless, releases the widely used "HH-RLHF" human preference dataset, and studies how RLHF behaves when scaled up and iterated over many rounds of fresh human feedback.
- **Relevance to DPO:** One of the two major contemporary large-scale RLHF systems (alongside InstructGPT) that DPO positions itself as a simpler alternative to; its released HH-RLHF preference dataset is also used directly in DPO's own dialogue experiments.
- **Significance:** A landmark Anthropic RLHF paper and the source of the widely used HH-RLHF preference dataset; reported to have roughly 3,400 citations on Semantic Scholar in recent snapshots, reflecting its central role in the LLM alignment literature.

### 34. [32] The Analysis of Permutations — Plackett, 1975
- **Link:** No arXiv version — see [official link (Wiley/JSTOR, DOI)](https://doi.org/10.2307/2346567)
- **Venue:** Journal of the Royal Statistical Society, Series C (Applied Statistics), 1975
- **Background:** Plackett proposed a probability model for entire rankings (not just pairwise comparisons), where each item has a "strength" parameter and the ranking is generated by repeatedly picking the strongest item from the remaining set. He applied it to real data like election voting patterns and horse-race finishing orders.
- **Relevance to DPO:** DPO's derivation is stated first for pairwise (Bradley-Terry) preferences but the paper explicitly notes the same reward reparameterization trick extends to the more general Plackett-Luce ranking model (for when several completions are ranked at once) — this is the paper (with Luce) that defines that model.
- **Significance:** A classic mid-1970s applied-statistics paper with roughly 847 citations per Semantic Scholar — modest by ML standards but foundational to ranking theory; the "Plackett" half of the now-ubiquitous "Plackett-Luce model" used throughout learning-to-rank and RLHF/preference-learning research.

### 35. [23] Individual Choice Behavior: A Theoretical Analysis — Luce, 2012 (orig. 1959)
- **Link:** No arXiv version — original Wiley 1959 edition / [Courier Dover reprint, 2012](https://store.doverpublications.com/products/9780486441367)
- **Venue:** Book (Wiley, 1959; Dover/Courier Corporation reprint, 2012)
- **Background:** Luce's book proposes "Luce's choice axiom": the relative probability of choosing item A over item B from a set shouldn't change depending on what other items are also available. From this simple, intuitive axiom, he mathematically derives a specific formula for choice probabilities — the same formula that underlies the Bradley-Terry model for pairwise comparisons.
- **Relevance to DPO:** Cited alongside Plackett as the theoretical origin of the Plackett-Luce family of preference/ranking models; DPO's whole approach rests on assuming human preferences follow a Bradley-Terry-style model, which is the pairwise special case of Luce's choice axiom.
- **Significance:** R. Duncan Luce (1925–2012) was one of the most influential mathematical psychologists of the 20th century; this book is a foundational text in choice theory and discrete-choice econometrics (it underlies later Nobel Prize-winning work by Daniel McFadden on discrete choice models). Exact modern citation count is hard to pin down across editions, but it is a canonical, extremely widely cited work in decision theory.

### 36. [17] Sequence Tutor: Conservative Fine-Tuning of Sequence Generation Models with KL-control — Jaques et al., 2017
- **Link:** [arxiv:1611.02796](https://arxiv.org/abs/1611.02796) (also [PMLR v70](https://proceedings.mlr.press/v70/jaques17a.html))
- **Venue:** ICML 2017 (PMLR v70, pages 1645–1654)
- **Background:** An RNN is first pre-trained normally on data (maximum likelihood), and that pretrained model is then treated as a "prior" to stay close to. A second copy is fine-tuned with reinforcement learning to score better on some domain-specific goal, but with a KL penalty that punishes drifting too far from the prior — so the model improves on the objective without forgetting what it learned or collapsing to repetitive output. Demonstrated on generating musical melodies and molecular structures.
- **Relevance to DPO:** This is one of the two papers DPO credits for the KL-constrained reward-maximization objective — DPO writes "Following prior works [17, 18], the optimization is formulated as..." and then gives Equation (3), which is the exact objective DPO's entire derivation starts from and reparameterizes. If you want to know where the `− β·KL(π || π_ref)` term in RLHF actually comes from, this is the origin.
- **Significance:** Reported at roughly 197 citations on Semantic Scholar — modest in raw count, but it is an early (pre-LLM) source of the "RL fine-tune, but stay near the pretrained prior via KL" idea that later became structural to RLHF. First author Natasha Jaques is a well-known RL researcher (Google Brain at the time, later faculty at the University of Washington).

### 37. [18] Human-centric Dialog Training via Offline Reinforcement Learning — Jaques et al., 2020
- **Link:** [arxiv:2010.05848](https://arxiv.org/abs/2010.05848)
- **Venue:** EMNLP 2020 (long paper)
- **Background:** The authors deployed dialogue models to real users, collected implicit feedback from actual conversations (signals like sentiment and how much the human's language mirrored the bot's), and then improved the model with offline RL — learning purely from that fixed logged dataset rather than by further live interaction. They again use KL-control to keep the policy near a pretrained prior language model, and add a "pessimism under uncertainty" strategy so the model does not chase overestimated rewards.
- **Relevance to DPO:** The second of the two "prior works" DPO cites as the source of its KL-constrained RL objective (Equation 3) — the starting point of DPO's derivation. It is also a direct precedent for learning a dialogue policy from human feedback without on-policy RL, which is close in spirit to what DPO does.
- **Significance:** A notable early application of KL-controlled offline RL to real human dialogue feedback, and a conceptual precursor to RLHF for chat models. Shares its first author with reference [17]; current citation count not independently verified here.

### 38. [31] Reinforcement learning by reward-weighted regression for operational space control — Peters and Schaal, 2007
- **Link:** No arXiv version — see [official link (ACM Digital Library)](https://doi.org/10.1145/1273496.1273590)
- **Venue:** ICML 2007
- **Background:** Peters and Schaal show how to turn a hard reinforcement-learning problem into an easier supervised-learning one: instead of using gradient-based policy search, they reweight each training example by its (exponentiated) reward and then just run ordinary regression, applying this to controlling a simulated robot arm.
- **Relevance to DPO:** This is an early example of the "reward-weighted regression" family of RL algorithms that reframe policy optimization as weighted supervised learning — a lineage DPO's related-work discussion places itself near, since DPO's own closed-form solution can also be read as a reweighting of the reference policy by reward.
- **Significance:** Has around 146 citations per ACM Digital Library (Semantic Scholar/Google Scholar figures were not independently confirmed here but are likely higher); an early, influential precursor to later "weighted regression" RL methods like Advantage-Weighted Regression (next entry).

### 39. [30] Advantage-Weighted Regression: Simple and Scalable Off-Policy Reinforcement Learning — Peng et al., 2019
- **Link:** [arxiv:1910.00177](https://arxiv.org/abs/1910.00177)
- **Venue:** arXiv preprint, 2019
- **Background:** The authors present Advantage-Weighted Regression (AWR), which trains a policy using two simple supervised-regression steps — one to fit a value function, one to fit the policy to actions weighted by how much better than average ("advantage") they turned out to be — instead of the usual more complex and unstable policy-gradient machinery, and show it can even learn from a fixed, static dataset.
- **Relevance to DPO:** AWR is a direct, modern instance of the reward/advantage-weighted-regression approach to RL that DPO cites as part of the "training LMs with RL for a variety of objectives" lineage its own reward-to-policy mapping is related to.
- **Significance:** Has 871 citations per Semantic Scholar; an influential and frequently cited method in offline RL, helping popularize weighted-regression alternatives to standard actor-critic RL.

### 40. [19] On reinforcement learning and distribution matching for fine-tuning language models with no catastrophic forgetting — Korbak et al., 2022
- **Link:** [arxiv:2206.00761](https://arxiv.org/abs/2206.00761)
- **Venue:** NeurIPS 2022
- **Background:** The paper compares two ways of steering a pretrained language model: "Reward Maximization" (standard RL, e.g. PPO) versus "Distribution Matching" (directly targeting a specific desired output distribution), and proves that some reward-maximization methods (like KL-regularized RL) are secretly already doing distribution matching.
- **Relevance to DPO:** This equivalence — that KL-constrained reward maximization is really matching a specific tilted target distribution — is precisely the theoretical bridge DPO exploits to derive its closed-form optimal policy, so this paper is cited as part of that "RL-as-distribution-matching" perspective.
- **Significance:** A more specialized, recent NeurIPS paper with 69 citations per Semantic Scholar; directly relevant conceptual groundwork for DPO's central derivation, even though it is not itself a landmark widely-cited paper.

### 41. [15] Aligning Language Models with Preferences through f-Divergence Minimization — Go et al., 2023
- **Link:** [arxiv:2302.08215](https://arxiv.org/abs/2302.08215)
- **Venue:** ICML 2023
- **Background:** This paper generalizes language model alignment by allowing any "f-divergence" (a broad mathematical family that includes KL divergence as one special case) to measure the gap between the model's output distribution and a desired target distribution, and finds that some other divergences (like Jensen-Shannon) can substantially outperform the standard KL-based approach.
- **Relevance to DPO:** Cited alongside Korbak et al. as part of the "alignment as divergence-minimization to an implicit target distribution" framework that underlies DPO's theoretical framing of RLHF.
- **Significance:** Has 127 citations per Semantic Scholar; part of a research line (with shared authors to the Korbak et al. paper above) developing "generative distributional control" as an alternative lens on RLHF that DPO situates its own contribution against.

### 42. [4] Generalized Results for the Existence and Consistency of the MLE in the Bradley-Terry-Luce Model — Bong and Rinaldo, 2022
- **Link:** [arxiv:2110.11487](https://arxiv.org/abs/2110.11487)
- **Venue:** ICML 2022 (Oral presentation)
- **Background:** This is a theoretical statistics paper proving new, more general conditions under which the maximum-likelihood estimator for the Bradley-Terry-Luce pairwise-comparison model actually exists and gives a reliable (consistent) answer — removing restrictive assumptions used in older analyses and covering realistic, incomplete comparison data (not every item compared to every other item).
- **Relevance to DPO:** DPO's practical training method is exactly maximum-likelihood fitting of a Bradley-Terry-style classifier on preference pairs; DPO cites this paper as rigorous justification that this MLE approach is statistically well-behaved (needs identifiability constraints, but is otherwise sound) rather than an ad hoc heuristic.
- **Significance:** Selected as an ICML 2022 oral presentation, a mark of recognized technical quality within the ML theory community; a specialized statistics reference rather than a broadly-cited mainstream ML paper — exact current citation count not independently verified here.

### 43. [22] Reinforcement Learning and Control as Probabilistic Inference: Tutorial and Review — Levine, 2018
- **Link:** [arxiv:1805.00909](https://arxiv.org/abs/1805.00909)
- **Venue:** arXiv tutorial/review, 2018
- **Background:** This widely-used tutorial shows that "maximum entropy" reinforcement learning — where an agent is rewarded not just for high reward but also for staying stochastic/exploratory — can be reframed as a probabilistic inference problem in a graphical model, unifying many different RL algorithms under one clean mathematical lens.
- **Relevance to DPO:** DPO's derivation of the closed-form optimal policy from the KL-constrained reward-maximization objective (a Boltzmann/Gibbs-style solution) draws directly on this "control as inference" viewpoint, and the paper is cited as the standard reference for that connection.
- **Significance:** Has 726 citations (103 of them flagged "highly influential") per Semantic Scholar; the standard go-to tutorial for the control-as-inference framework, cited across a huge swath of modern RL and RLHF literature despite being an expository review rather than a paper with novel experimental results.

### 44. [24] Learning Word Vectors for Sentiment Analysis — Maas et al., 2011
- **Link:** No arXiv version — see [official link (ACL Anthology)](http://www.aclweb.org/anthology/P11-1015)
- **Venue:** ACL 2011
- **Background:** This paper introduces the IMDb Large Movie Review dataset and a method for learning word vectors that capture sentiment, not just topic, establishing what became the standard benchmark dataset for binary (positive/negative) sentiment classification.
- **Relevance to DPO:** The IMDb dataset from this paper is used directly in DPO's "controlled sentiment generation" experiment: given a movie-review prefix, the policy must generate a positive-sentiment continuation, with preferences constructed automatically using a sentiment classifier.
- **Significance:** One of the most heavily cited resources in NLP, with 5,706 citations per Semantic Scholar; the IMDb sentiment dataset it introduced remains a near-ubiquitous benchmark more than a decade later.

### 45. [43] TL;DR: Mining Reddit to Learn Automatic Summarization — Völske et al., 2017
- **Link:** No arXiv version — see [official link (ACL Anthology)](https://aclanthology.org/W17-4508)
- **Venue:** Workshop on New Frontiers in Summarization (EMNLP), 2017
- **Background:** The authors show that Reddit posts often end with a self-written "TL;DR" (too long; didn't read) summary line, and that mining millions of these pairs gives a free, large-scale dataset for training summarization models — resulting in the Webis-TLDR-17 corpus.
- **Relevance to DPO:** The Reddit TL;DR dataset from this paper is exactly the dataset DPO uses for its summarization experiments, following the earlier RLHF summarization work of Stiennon et al. (2020) that also built on this same dataset.
- **Significance:** Citation count could not be independently verified here, but the Webis-TLDR-17 dataset it introduced became the standard testbed for RLHF-based summarization research (most notably OpenAI's "Learning to Summarize from Human Feedback"), making it a foundational data resource for the entire RLHF-for-summarization subfield that DPO evaluates on.

### 46. [44] CarperAI/trlx: v0.6.0 — von Werra et al., 2023
- **Link:** No arXiv version — [Zenodo software release](https://doi.org/10.5281/zenodo.7790115) / [GitHub repository](https://github.com/CarperAI/trlx)
- **Venue:** Software release (Zenodo-archived GitHub repository)
- **Background:** trlx is an open-source library for training large language models with reinforcement learning from human feedback at scale, supporting algorithms like PPO and ILQL across multi-GPU/distributed setups; this v0.6.0 release added support for LLaMA/Alpaca models and T5.
- **Relevance to DPO:** DPO's paper states directly that its summarization SFT model was "fine-tuned on human-written summaries with the TRLX framework for RLHF" — i.e., this library is the actual training infrastructure DPO used to prepare the GPT-J-based SFT and PPO baseline models for its Reddit TL;DR experiments.
- **Significance:** Not an academic paper but a practically important, widely-used open-source RLHF training library from the 2022–2023 era (roughly 4,750 GitHub stars as of this writing), predating the later dominance of Hugging Face's TRL library; cited via its versioned Zenodo release for reproducibility.

### 47. [10] Exploring the Use of Large Language Models for Reference-Free Text Quality Evaluation: A Preliminary Empirical Study — Chen et al., 2023
- **Link:** [arxiv:2304.00723](https://arxiv.org/abs/2304.00723)
- **Venue:** arXiv preprint, 2023
- **Background:** This empirical study tests whether large language models (especially ChatGPT) can judge the quality of generated text — fluency, coherence, relevance, etc. — without needing a "gold standard" reference answer to compare against, finding that these LLM judgments correlate well with human judgments and beat many traditional automatic metrics.
- **Relevance to DPO:** DPO's paper cites work showing "LMs can be better automated evaluators than existing metrics" as justification for its own methodology of using GPT-4 to compute win-rates for summarization and dialogue quality instead of relying solely on costly human evaluation or noisy metrics like ROUGE.
- **Significance:** Has 126 citations per Semantic Scholar; a moderately-cited but representative early entry in the fast-growing "LLM-as-judge" literature that became a standard evaluation practice for exactly the kind of post-training methods (RLHF, DPO) this paper is part of.

### 48. [45] GPT-J-6B: A 6 Billion Parameter Autoregressive Language Model — Wang and Komatsuzaki, 2021
- **Link:** No arXiv version — [official link (GitHub repository, mesh-transformer-jax)](https://github.com/kingoflolz/mesh-transformer-jax)
- **Venue:** GitHub repository / open-source model release, May 2021
- **Background:** This release provided GPT-J-6B, an openly available 6-billion-parameter GPT-style language model trained on The Pile, together with the JAX-based codebase used to train it — at a time when comparably-sized models like GPT-3 were closed, API-only products.
- **Relevance to DPO:** GPT-J is used directly in DPO's experiments — both as a zero-shot prompting baseline for the summarization task and as the underlying base model for the supervised fine-tuned (SFT) checkpoint that DPO, PPO, and Preferred-FT all start from in the Reddit TL;DR summarization experiments.
- **Significance:** One of the largest openly-released GPT-style models at the time of its release and a widely-used research base model in the period before LLaMA (2023); the underlying GitHub repository has roughly 6,370 stars — a practically important open-source milestone rather than a peer-reviewed paper.

### 49. [3] Pythia: A Suite for Analyzing Large Language Models Across Training and Scaling — Biderman et al., 2023
- **Link:** [arxiv:2304.01373](https://arxiv.org/abs/2304.01373)
- **Venue:** ICML 2023
- **Background:** Biderman et al. (EleutherAI) release Pythia, a suite of 16 openly available language models (70 million to 12 billion parameters) all trained on exactly the same public data in exactly the same order, with 154 saved checkpoints throughout training for each — letting researchers study exactly how model behavior (memorization, bias, few-shot ability) develops as training and scale increase.
- **Relevance to DPO:** DPO uses Pythia-2.8B as the base pretrained model for its single-turn dialogue experiments on the Anthropic Helpful/Harmless dataset (both as a 2-shot prompting baseline and as the starting point for the SFT/Preferred-FT/DPO models, since no dedicated pretrained SFT model existed for that setting).
- **Significance:** Has 2,017 citations per Semantic Scholar — a very high figure for a 2023 paper; a landmark fully-open "model + data + checkpoints" release that stood in deliberate contrast to closed models like GPT-3, and has become a widely used resource for interpretability and scaling research.

### 50. [46] Neural Text Generation with Unlikelihood Training — Welleck et al., 2019
- **Link:** [arxiv:1908.04319](https://arxiv.org/abs/1908.04319)
- **Venue:** arXiv preprint, 2019 (later ICLR 2020)
- **Background:** The authors point out that training language generators purely by maximum likelihood tends to make them repetitive and dull, because likelihood training only ever pushes probabilities up, never down. Their fix, "unlikelihood training," adds a term that explicitly pushes down the probability of unwanted tokens (e.g., ones that would cause repetition), producing less repetitive text without hurting overall fluency.
- **Relevance to DPO:** DPO uses "Unlikelihood" as one of its baseline methods across experiments — a simple approach that maximizes the probability of the preferred completion and minimizes the probability of the dispreferred one, giving DPO a natural point of comparison since it also increases/decreases likelihoods of preferred/dispreferred completions (but with DPO's dynamic importance weighting rather than a fixed coefficient).
- **Significance:** Has 636 citations per Semantic Scholar; an influential fix for the well-documented repetition/degeneration problem in neural text generation, and conceptually a direct ancestor of DPO's own idea of training on both a "positive" and a "negative" example simultaneously.

### 51. [26] Abstractive Text Summarization Using Sequence-to-Sequence RNNs and Beyond — Nallapati et al., 2016
- **Link:** [arxiv:1602.06023](https://arxiv.org/abs/1602.06023) (also on [ACL Anthology](https://aclanthology.org/K16-1028))
- **Venue:** CoNLL 2016
- **Background:** This paper adapts the attention-based encoder-decoder recurrent neural network architecture (originally built for machine translation) to abstractive text summarization — where the model writes a novel summary in its own words rather than just copying sentences — and introduces several extensions to better handle rare words, key phrases, and document structure, setting strong results on CNN/DailyMail-style news summarization.
- **Relevance to DPO:** Cited as background on neural sequence-to-sequence abstractive summarization methods, situating DPO's own summarization experiments (and its later CNN/DailyMail out-of-distribution generalization test) within the established lineage of neural approaches to the summarization task.
- **Significance:** One of the earliest and most influential papers applying neural seq2seq/attention models to abstractive summarization; had roughly 773 citations on Semantic Scholar as of 2020 and is almost certainly higher today, though a current exact count was not independently confirmed here.
