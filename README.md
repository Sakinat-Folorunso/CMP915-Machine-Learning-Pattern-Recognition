# CMP915 Machine Learning and Pattern Recognition: Student Lab Notebooks

Dr Sakinat Folorunso, Associate Professor of AI Systems, Department of Computer Sciences, Olabisi Onabanjo University.

Fourteen weekly notebooks for the Ph.D. course CMP915. Each week has its own folder holding one starter notebook. Every code line carries a comment. Complete the `TODO` cells; the `run_test` cells print PASS or FAIL and never crash.

| Week | Folder | Topic | Data |
|---|---|---|---|
| 1 | `week01_bayes_decision_rules/` | Bayes decision rules | simulated |
| 2 | `week02_statistical_learning_theory/` | Statistical learning theory | bundled digits |
| 3 | `week03_em_gaussian_mixture/` | EM for Gaussian mixtures | simulated |
| 4 | `week04_gaussian_processes/` | Gaussian processes and kernels | simulated |
| 5 | `week05_optimisers_and_implicit_bias/` | Optimisers and implicit bias | bundled digits |
| 6 | `week06_contrastive_representations/` | Self-supervised representations | bundled digits |
| 7 | `week07_attention_and_lora/` | Attention and LoRA | simulated |
| 8 | `week08_generative_models_and_tokenisation/` | VAE, BPE tokenisation, bits per character | synthetic language |
| 9 | `week09_experimental_rigour_and_statistics/` | Experimental rigour and statistics | bundled and synthetic |
| 10 | `week10_conformal_prediction_and_irm/` | Conformal prediction, shift, IRM | bundled digits |
| 11 | `week11_federated_learning_and_privacy/` | FedAvg, FedProx, DP | bundled digits |
| 12 | `week12_fairness_and_explainability/` | Fairness and explainability | synthetic lending data |
| 13 | `week13_low_resource_and_cultural_data/` | Low-resource and cultural data | synthetic writing system |
| 14 | `week14_symposium_and_reproducibility/` | Symposium and reproducibility package | demo package |

**Synthetic data (Weeks 8, 12, 13).** These stand in for data that cannot be shipped. They exercise the pipeline and say nothing about any real language or population. Replace them with licensed, consented data and complete the provenance, datasheet and FAIR records before claiming anything about real data.

## Option A: Google Colab (no installation)
1. Open a week's folder and click the **Open in Colab** badge at the top of the notebook.
2. Colab has numpy, scipy, scikit-learn, matplotlib and torch. Files vanish when the session ends: download `results/` and `REPORT.md` before you close it.

## Option B: Anaconda / local Jupyter
    conda create -n cmp915 python=3.11
    conda activate cmp915
    conda install numpy scipy scikit-learn matplotlib jupyter
    pip install torch
    jupyter lab

Section 0 of every notebook checks the environment and installs any missing package.

Seed 42 is the primary seed; multi-seed runs use seeds 42 to 51 and report 95% t-intervals.
