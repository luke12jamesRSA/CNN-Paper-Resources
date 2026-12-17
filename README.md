# Fault Diagnosis of Rotating Machinery with CNNs (MECH 492, T26)

Code, results, figures and presentation for our MECH 492 final project at the University of Nebraska-Lincoln.
By Luke James and Ryan Hurdt, Fall 2026.

We classify bearing faults from drive-end vibration data in the
[Case Western Reserve University (CWRU) bearing dataset](https://engineering.case.edu/bearingdatacenter).
We compare hand-crafted features with a classical classifier (SVM, random forest) against a 1D CNN that reads the raw signal, and against several 1D ResNets.

## Main results (macro-F1)

| Model | LOLO, 10-class (unseen load) | LOSO, 4-class (unseen bearing) |
|---|---|---|
| SVM on 27 features | 0.999 | 0.50 |
| Random forest on 27 features | 0.990 | 0.62 |
| 1D CNN (22k params) | 0.981 | 0.618 |
| ResNet-S (24.6k params) | 0.990 | 0.566 |
| ResNet-D (171k params) | 0.991 | 0.551 |
| Plain-D (ResNet-D without skips) | 0.996 | 0.519 |

- **LOLO** (leave-one-load-out): train on three motor loads, test on the fourth. No recording appears in both train and test.
- **LOSO** (leave-one-size-out): also hold out one fault size, so the test bearing was never seen during training.

Every model is near perfect on an unseen load but drops to about 0.5–0.6 on an unseen bearing. CWRU has only one physical bearing per fault type and size, so the models partly learn which bearing they're looking at instead of the fault itself.

## What's in this repo

| Folder | Contents |
|---|---|
| `src/` | All Python code: data loading, splits, features, models, training, studies, figures |
| `results/` | Metrics and predictions (CSV) for every model and test |
| `figures/` | Figures used in the report and slides |
| `models/` | Trained CNN weights (PyTorch `.pt`) |
| `deck/` | Presentation. Open `deck/index.html` in a browser; there's also a PDF copy |
| `viz/` | Interactive 3D CNN visualization. Open `viz/index.html` in a browser |
| `report/` | Report PDF |
| `data/` | Recording manifest and window index. The raw `.mat` files aren't included (see below) |
| `CLAUDE.md`, `PROJECT_PLAN.md` | Project notes and the instructions we gave Claude Code, which wrote the code |

## How to reproduce

You need Python 3.10 or newer.

```bash
pip install -r requirements.txt
python -I src/download.py        # downloads the 40 CWRU .mat files into data/raw/
python -I src/catalog.py         # builds the manifest and 5 kHz low-passed 12 kHz signals
python -I src/dataset.py --train-stride 1024 --val-mode time
python -I src/sanity_checks.py   # must print "All leakage checks passed."
python -I src/baseline.py        # SVM + random forest
python -I src/train_cnn.py       # 1D CNN
python -I src/train_resnet.py    # ResNet variants
python -I src/compare_resnet.py  # comparison tables and figures
```

`src/studies.py` and `src/physics_figs.py` run the extra studies: data amount, model size, timing, envelope spectra and filter plots.
