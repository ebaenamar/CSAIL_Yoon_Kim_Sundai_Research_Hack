# CSAIL Yoon Kim Sundai Research Hack

**Architecture Benchmark Hack: Task-Specific Trade-offs Between Transformers and Modern Parallelizable Recurrent Architectures at Small Scale**

Technical report from a one-day research sprint organized by Sundai Club, proposed by Prof. Yoon Kim (MIT CSAIL), and co-organized by Aldo Pareja and Eduardo Baena.

## Overview

This event brought together graduate students and researchers to systematically evaluate modern sequence modeling architectures on the Multi-Query Associative Recall (MQAR) benchmark. Four teams conducted controlled experiments across four major architectural families:

1. **Quadratic-complexity attention mechanisms**: 2-Simplicial Attention, DeltaFormer, PaTH
2. **Delta-rule-based linear Transformers**: DeltaNet, MesaNet, RWKV-7
3. **State-space models**: Mamba-2, Gated Linear Attention
4. **Classic recurrent networks**: LSTM, GRU

All architectures were evaluated on the same experimental grid, varying sequence lengths (up to 2048 tokens) and memory densities (64–512 key–value pairs) to stress-test their long-range, high-density recall capabilities.

## Event Details

- **Date**: October 5, 2025
- **Location**: MIT CSAIL / Sundai Club
- **Format**: One-day in-person research sprint
- **Keynote**: Prof. Yoon Kim (MIT CSAIL)
- **Organizers**: Aldo Pareja, Eduardo Baena
- **Participants**: 16 researchers from MIT, Northeastern, Harvard, UCSD, and industry

## Benchmark: Multi-Query Associative Recall (MQAR)

MQAR is a synthetic diagnostic designed to expose how well models retrieve stored key–value associations as sequence length and memory density grow. Unlike open-ended benchmarks, MQAR isolates memory retrieval dynamics, making it particularly useful for evaluating core architectural properties.

**Experimental protocol:**
- Sequence length: up to 2048 tokens
- Memory density: 64–512 key–value pairs
- Vocabulary size: number of keys + 1
- Evaluation: recall accuracy on held-out queries

## Key Findings

The technical report reveals clear differences in how inductive biases translate into scalability, stability, and recall performance across architectural families. Results provide actionable insights for the design of efficient alternatives to standard Transformers.

## Files

- `CSAIL_Yoon_Kim_Sundai_Research_Hack.pdf` - Full technical report
- `figure1_main_results.*` - Main benchmark results
- `figure2_heatmap.*` - Performance heatmaps across configurations
- `figure3_seed_variance.*` - Seed sensitivity analysis
- `figure4_architectures.*` - Architectural comparison
- `paper/` - LaTeX source files
- `sections/` - Report sections
- `references.bib` - Bibliography

## Methodology

The hack format prioritized iteration speed, shared debugging, and methodological consistency:

- **Single benchmark**: MQAR was chosen as the sole task to reduce experimental noise
- **In-person iteration**: Real-time collaboration enabled rapid debugging and parameter tuning
- **Preconfigured compute**: Eight GPU machines on vast.ai with standardized environment
- **Shared infrastructure**: Common training and evaluation pipeline ensured reproducibility

This focused structure enabled teams to complete end-to-end experiments—design, training, and evaluation—within a single day.

## Authors

Aldo Pareja, Eduardo Baena, Artem Lukoianov, Rohan Awhad, Goutham Yadavalli, Mihir Athale, Oleg Silkin, Akash Srivastava, Luca Sfragara, Nikolay Vyahhi, Guangxuan Xu, Michelle Song, Alexander Ivkin, Istvan Sleder, Lazortech, Jack Yu, Konstantina Yaneva

## Affiliations

- Sundai Club / MIT-IBM Watson AI Lab, MIT
- Sundai Club / CSAIL, MIT
- Khoury College of Computer Sciences, Northeastern University
- Red Hat
- Independent Researcher
- Sundai Club / College of Engineering, Northeastern University
- Harvard
- UCSD
- Tsai Boyden Labs, MIT

## License

This technical report is shared for research and educational purposes.

## Acknowledgments

- Prof. Yoon Kim (MIT CSAIL) for proposing the benchmark and delivering the keynote
- Sundai Club for organizing the event
- All participants for their contributions to the comparative analysis
