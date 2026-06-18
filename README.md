# Parameter Tuning in LLM Text Generation

Research project exploring how **Temperature**, **Top-K**, and **Top-P (Nucleus Sampling)** affect text generation quality across different text styles using GPT-2 Medium.

## Research Question

> How do sampling parameters influence the diversity, coherence, and style-appropriateness of LLM-generated text?

## Setup

```bash
git clone <your-repo-url>
cd parameter_tuning_project

pip install -r requirements.txt

jupyter notebook parameter_tuning.ipynb
```

**Requirements:** Python 3.9+, ~1.5 GB disk (model weights), CPU or GPU.

For Google Colab: open `parameter_tuning.ipynb`, uncomment the pip install cell, run all.

## Experiment Design

**Model:** GPT-2 Medium (345M parameters, HuggingFace)

**Text styles:**
| Style | Prompt type |
|-------|-------------|
| `creative` | Story continuation |
| `factual` | Scientific explanation |
| `dialogue` | Customer support dialog |
| `technical` | Code/algorithm explanation |

**Parameters swept:**
| Parameter | Values tested |
|-----------|--------------|
| Temperature | 0.3, 0.7, 1.0, 1.4, 1.8 |
| Top-K | 0, 10, 50, 100 |
| Top-P | 0.7, 0.9, 0.95, 1.0 |

Total: **320 generations** (4 styles × 5 temps × 4 top_k × 4 top_p)

## Metrics

- **Diversity Score** — ratio of unique tokens to total tokens (lexical diversity proxy)
- **Generation Time** — inference latency per sample
- Visual comparison of generated text quality at extreme parameter values

## Output Files

| File | Description |
|------|-------------|
| `results.csv` | All 320 generated samples with parameters and metrics |
| `experiment.log` | Full experiment log with timestamps |
| `experiment_summary.json` | Summary statistics and best config |
| `plot_temperature_topp.png` | Temperature/Top-P vs Diversity line plots |
| `plot_heatmap.png` | Heatmap: Temperature × Top-K → Diversity by style |
| `plot_boxplot.png` | Diversity distribution by text style |

## Key Findings

- **Temperature** has the strongest effect on diversity across all styles
- **Top-P=0.9** consistently improves coherence vs Top-P=1.0
- **Factual/technical** styles benefit from low temperature (0.3–0.5)
- **Creative** style benefits from higher temperature (0.9–1.2)
- Best general-purpose config: `temperature=0.7, top_k=50, top_p=0.9`

## Recommended Configs by Style

| Style | Temperature | Top-K | Top-P |
|-------|------------|-------|-------|
| Factual | 0.3–0.5 | 10–50 | 0.7–0.9 |
| Dialogue | 0.6–0.8 | 50 | 0.9 |
| Creative | 0.9–1.2 | 50–100 | 0.95 |
| Technical | 0.2–0.5 | 10–50 | 0.7–0.9 |

## Project Structure

```
parameter_tuning_project/
├── parameter_tuning.ipynb   # Main experiment notebook
├── requirements.txt         # Python dependencies
├── README.md                # This file
├── results.csv              # Generated after running notebook
├── experiment.log           # Generated after running notebook
├── experiment_summary.json  # Generated after running notebook
└── plots/                   # Generated plots
```

