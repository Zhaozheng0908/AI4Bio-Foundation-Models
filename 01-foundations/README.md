# Day 1 · Check your environment

Run these commands from the repository root.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install numpy torch
python -c 'import numpy as np, torch; x = torch.from_numpy(np.arange(4)); print(torch.__version__, x @ x)'
```

Expect the PyTorch version followed by `tensor(14)`. Record your versions and result in the [learning log](../LEARNING_LOG.md).
