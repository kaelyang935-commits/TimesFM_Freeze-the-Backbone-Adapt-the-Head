# TimesFM: Freeze the Backbone, Adapt the Head

This repository contains code for adapting the TimesFM model for anomaly detection on the Server Machine Dataset (SMD).

## Description

The code leverages Google's [TimesFM](https://github.com/google-research/timesfm) (Time Series Foundation Model) and adapts its head for specific downstream tasks while freezing the backbone.

## Prerequisites

- Python 3.8+
- CUDA-capable GPU (recommended)

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/kaelyang935-commits/TimesFM_Freeze-the-Backbone-Adapt-the-Head.git
   cd TimesFM_Freeze-the-Backbone-Adapt-the-Head
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Usage

The main script is `TimesFM_Freeze the Backbone, Adapt the Head.py`. This script was exported from a Google Colab notebook and may contain environment-specific setup commands.

```bash
python "TimesFM_Freeze the Backbone, Adapt the Head.py"
```

## Dataset

The code automatically downloads the Server Machine Dataset (SMD) from the [OmniAnomaly](https://github.com/NetManAIOps/OmniAnomaly) repository.

## Acknowledgments

- [TimesFM](https://github.com/google-research/timesfm)
- [OmniAnomaly](https://github.com/NetManAIOps/OmniAnomaly)

