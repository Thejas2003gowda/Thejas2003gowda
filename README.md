# Thejas Nagesh Gowda

MS in Artificial Intelligence at RIT, graduating May 2027. I work on GPU cluster scheduling, parallel programming with CUDA and MPI, and LLM agents.

As a graduate research assistant at RIT's Center for Accessibility and Inclusion Research, I run and debug multi-agent LLM systems that make charts, and I built CRAFT, a tool that checks those charts for screen-reader users. It caught 104 of 130 test cases with known problems.

## Projects

| Project | Result |
|---|---|
| [**GPU job placement with self-organizing maps**](https://github.com/Thejas2003gowda/dsci650-som-placement) · course project<br>Simulator that replays 111,856 jobs from Microsoft's Philly trace on a simulated 2,336-GPU cluster, with scheduling split across 2–5 MPI agents. | In the busiest weeks, with up to 4 agents, the median job finished within 13% of the best central scheduler (31% on a 7% smaller cluster), though average wait rose from 2 to 20 minutes. The MPI run gives exactly the same schedule as one process. |
| **CUDA and MPI programming** · coursework (private course repo)<br>CUDA kernels, my own MPI collectives, an MPI particle swarm optimizer. | 2D convolution: 0.8 ms on a GTX 1080 vs 74 ms for my faster CPU version. Explained a 40–46% MPI slowdown: 7.7 KB messages go over Open MPI's 4 KB eager limit. |
| [**Reinforcement learning for ordering GPU jobs**](https://github.com/Thejas2003gowda/rl-gpu-scheduler) · course project<br>DQN and PPO agents pick the next job; the pass/fail test was fixed in advance. | Only DQN passed, about 1 percentage point ahead of the best simple rule in 2 of 3 cluster sizes. Run-time guesses pick the shorter of two nearby jobs only 52–54% of the time. |
| [**Orbit determination agent**](https://github.com/Thejas2003gowda/orbit-dashboard) · team project<br>I built the Claude tool-use agent that runs our orbit pipeline through 7 tools and explains each result in a Streamlit app. | Our team won the RIT Graduate Showcase 2026. |
| [**Audio deepfake detector**](https://github.com/Thejas2003gowda/audio-deepfake-detector) · personal project<br>ResNet-18 fine-tuned on audio spectrograms (ASVspoof 2019). | 5.55% equal error rate (lower is better) on 71,237 test clips, including attack types not seen in training. |

## Publication

K. Mattu, A. Dhall, A. Naguru, S. Sehgal, **T. Gowda**, H. Sung. *SAAKTH at BEA 2026 Shared Task 1: L1-Aware English Vocabulary Difficulty Prediction with Hybrid Transformer and Psycholinguistic Features.* BEA 2026 workshop at ACL 2026. Our team placed 6th, with 19–22% lower error (RMSE) than the baseline. [ACL Anthology](https://aclanthology.org/people/thejas-gowda/unverified/)

## Skills

C++, Python, CUDA, MPI · PyTorch, reinforcement learning · LLM agents (Claude API, Qwen)

## Contact

[tl6153@g.rit.edu](mailto:tl6153@g.rit.edu) · [LinkedIn](https://www.linkedin.com/in/thejasnageshgowda) · [Website](https://thejas2003gowda.github.io)
