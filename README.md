# Offline RL for Wi-Fi 6 (802.11ax) TWT Mode Selection in ns-3 (UL-only)

This project implements offline reinforcement learning to select IEEE 802.11ax access modes
(CAM and dTWT variants) for uplink-only scenarios using ns-3 simulation traces. The work
builds on the ns-3 TWT design and evaluation framework released by Venkateswaran et al. [1].

## Baseline and Source
We use the methodology and ns-3 implementation from:
[1] S. K. Venkateswaran, C.-L. Tai, R. Garnayak, Y. Ben-Yehezkel, Y. Alpert, and R. Sivakumar,
“IEEE 802.11ax Target Wake Time: Design and Performance Analysis in ns-3,” in 2024 Workshop on ns-3,
Barcelona, Spain: ACM, Jun. 2024, pp. 10–18. doi: 10.1145/3659111.3659115.

## What is Implemented
- Offline Deep Q-Network (DQN) policy for TWT mode selection
- Offline Dueling DQN policy for TWT mode selection
- Evaluation against static baselines: CAM, dTWT1, dTWT2, dTWT3
- Metrics: UL throughput and UL 95th-percentile latency (vs. number of STAs up to 16)

## Repository Contents
- `Umme_Farhana_RL_project.ipynb` : main notebook (data processing, training, evaluation, plots)
- `Final-Report-Umme.docx` : final written report
- `dqn_rl_results_UL_upto16.csv` : DQN evaluation results
- `dueling_dqn_rl_results_UL_upto16.csv` : Dueling DQN evaluation results
- `*.png` : generated plots (training loss, throughput/latency vs N_STA)

## How to Run (One-command)
1) Create and activate a Python environment (recommended):
- Python 3.9+ suggested

2) Install dependencies:
```bash
pip install -r requirements.txt
3) Run the notebook:
```bash
jupyter notebook Umme_Farhana_RL_project.ipynb

