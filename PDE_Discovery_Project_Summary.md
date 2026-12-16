# Robust PDE Discovery under Correlated Noise

**M.Tech Thesis | Research Project Summary**

**Guggella Chaitanya Reddy | ZDA25M010**  
M.Tech in Data Science and Artificial Intelligence  
IIT Madras Zanzibar | Guide: Dr. Manoj Kumar  
July 2026 – Ongoing

## Research objective

Discover governing partial differential equations (PDEs) directly from noisy spatiotemporal measurements, identifying both the active equation terms and their coefficients without prior knowledge of the noise colour or variance.

## Technical scope

Developed a scientific machine learning framework using weak-form formulations, spectral analysis, statistical estimation and sparse regression. The research addresses derivative noise amplification, correlated measurement errors, model selection and reliable coefficient estimation on complete regular-grid data.

## Experimental evaluation

Evaluated six simulated PDE systems: heat, Burgers, advection-diffusion, reaction-diffusion, Korteweg-de Vries and Kuramoto-Sivashinsky. The benchmark includes clean observations and white, pink and brown noise at five amplitude SNR levels (1, 2, 5, 10 and 20).

| Method | Complete recoveries | Recovery rate |
| --- | ---: | ---: |
| **Proposed framework** | **429 / 576** | **74.48%** |
| UBIC (reimplementation) | 176 / 576 | 30.56% |
| WG-IDENT (reimplementation) | 140 / 576 | 24.31% |
| LES-SINDy (reimplementation) | 19 / 576 | 3.30% |

Complete recovery means exact identification of equation terms and relative coefficient error of at most 10%. Results are from six noise replicates of the same simulated trajectories; baseline implementations are not original author code.

Noise colour was correctly identified in 2,250 of 2,250 synthetic noisy cases within the tested noise family. Recovery remains challenging under severe brown noise.

## Research status and availability

Manuscript in preparation; expanded benchmarking is ongoing. Detailed methodological innovations and source code are withheld pending publication and appropriate approval. The results above are preliminary research findings, not peer-reviewed claims.

*Source: ongoing M.Tech thesis manuscript, December 2026.*
