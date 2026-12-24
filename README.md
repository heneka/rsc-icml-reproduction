# RSC-ICML reproduction

**GPU used: NVIDIA A100 (SXM4, 80 GB) on Google Colab**

This is a course reproduction (CENG526, IZTECH) of the paper
*RSC: Accelerate Graph Neural Networks Training via Randomized Sparse Computations* (Liu et al., ICML 2023).
The original code is at https://github.com/zirui-ray-liu/RSC-ICML.

The notebook [RSC_Colab_new.ipynb](RSC_Colab_new.ipynb) contains the Colab run and its output.
It uses a copy of the original code with small compatibility changes. That code is not included here.

## Hardware

| | Ours | Paper |
|---|---|---|
| GPU | 1 x NVIDIA A100 80 GB | NVIDIA RTX 3090 24 GB |
| Machine | Google Colab | Server with 4 x RTX 3090, AMD EPYC 7282, 252 GB RAM |

## Software

| | Ours | Paper |
|---|---|---|
| Python | 3.12 | not stated |
| PyTorch | 2.11.0 | 1.9.0 |
| CUDA | 12.8 | 11.1 |
| PyTorch Geometric | 2.8.1 | 1.7.2 |
| torch-sparse | 0.6.18 | 0.6.12 |
| torch-scatter | 2.1.2 | 2.0.8 |
| OGB | 1.3.6 | 1.3.2 |

GPU driver: 580.82.07.

## Results

We used **Reddit2** because the Reddit download failed. The paper used Reddit.
We ran each Table 3 experiment 3 times. The paper ran 10 times.

### Accuracy and training speedup (paper Table 3)

"Speedup" is training time without RSC divided by training time with RSC.

| Dataset | Model | Paper | Paper + RSC | Paper speedup | Ours | Ours + RSC | Our speedup |
|---|---|---|---|---|---|---|---|
| Reddit / Reddit2 | GCN | 95.33 | 95.13 | 1.47x | 95.32 ± 0.05 | 95.25 ± 0.03 | 1.42x |
| Reddit / Reddit2 | GraphSAGE | 96.61 | 96.52 | 1.32x | 96.64 ± 0.05 | 96.59 ± 0.01 | 1.36x |
| Reddit / Reddit2 | GCNII | 96.71 | 96.50 | 1.45x | 96.80 ± 0.02 | 96.43 ± 0.17 | 1.28x |
| ogbn-proteins | GCN | 71.99 | 71.60 | 1.51x | 71.99 ± 0.36 | 71.70 ± 0.68 | 1.36x |
| ogbn-proteins | GraphSAGE | 76.09 | 76.30 | 1.60x | 76.55 ± 0.40 | 76.73 ± 0.25 | 1.50x |
| ogbn-proteins | GCNII | 73.79 | 75.20 | 1.41x | 74.34 ± 0.36 | 75.27 ± 0.82 | 1.23x |

Note: the summary cell in the notebook shows older GCNII + RSC results (95.96 and 69.45).
Those runs used a smaller budget than the paper. The GCNII numbers above come from the later
rerun cell, which uses the paper's budget.

### Speed of one backward sparse multiplication (paper Table 2)

| Dataset | Paper SpMM | Our SpMM | Paper SpMM mean | Our SpMM mean |
|---|---|---|---|---|
| Reddit / Reddit2 | 11.6x | 14.34x | 5.92x | 14.74x |
| Yelp | 3.49x | 5.24x | 1.75x | 5.15x |
| ogbn-proteins | 2.89x | 10.89x | 8.26x | 15.82x |

## In short

- Accuracy with RSC is close to the paper.
- Training speedup is mostly smaller than in the paper.
- The single operation speedup is larger than in the paper.
