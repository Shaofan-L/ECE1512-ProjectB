# ECE1512 Project B

This project contains a JPEG restoration CNN and the course’s RDVQ-inspired image codec. The notebooks include saved outputs. The report explains the methods and results.

## Environment and Data

The experiments used Windows, Python 3.12.10, PyTorch 2.11.0+cu128, and an NVIDIA RTX 5070 Ti Laptop GPU. The following commands install the dependencies and open JupyterLab from the project root.

```bash
python -m pip install -r jpeg_restoration_notebook/requirements.txt
python -m pip install -r dnn_compression_notebook/requirements.txt
python -m pip install jupyterlab ipykernel
python -m jupyterlab
```

The kernel must use this Python environment. GPU use needs a compatible CUDA-enabled PyTorch build. Each notebook should use a separate fresh kernel because the folders contain helper modules with the same names.

The dataset is available from [ADPPatches](https://huggingface.co/datasets/LeonYe/ADPPatches). The extracted `data_1um_bicubic/` folder belongs beside `jpeg_restoration_notebook/` and `dnn_compression_notebook/`. The setup cells resolve `DATA_ROOT` from this layout. The saved split manifest must remain available. The compression setup uses a local manifest copy when the dataset root changes.

## Run the Saved Experiments

The dataset and saved checkpoints are required to evaluate the models. The reader can restart each kernel and run its notebook from top to bottom. The optional installation and Colab cells can remain unrun in a prepared local environment.

| Notebook | Settings for the saved models |
|---|---|
| `jpeg_restoration_notebook/JPEG_Restoration_Student.ipynb` | `TRAIN_MODELS = False`; the notebook loads `runs/spatial_only/best.pt` |
| `dnn_compression_notebook/DNN_Compression_Student.ipynb` | `REUSE_CHECKPOINT = OUTPUT_ROOT / 'controlled_20261205_181416_907446/lambda_0.0001/best.pt'`; `RUN_SWEEP = False`; `TRAIN_SOFT = False`; `RUN_DENSE_JPEG = True` |

These controls skip training and keep evaluation available. The compression notebook uses the saved four-weight sweep and soft-training model. Its dense JPEG and ablation cells may reuse saved comparison CSVs. The restoration evaluation tests Q10, Q15, Q20, Q25, and Q30. The compression evaluation uses the same 256 held-out crops across all conditions.

## Train New Models

The new run needs a fresh output location so it keeps the reported checkpoints intact.

1. The restoration notebook uses `TRAIN_MODELS = True` and a new `OUTPUT_ROOT`. Its remaining cells train, select the best validation checkpoint, and evaluate the five qualities.
2. The compression notebook uses `REUSE_CHECKPOINT = None` to create its initial model. The warm-start option remains enabled.
3. The rate-weight cell uses `RUN_SWEEP = True`. It creates a new controlled directory and fits four models from one shared initialization. It also sets the controlled `lambda_0.0001` model as the active baseline.
4. The next cell uses `TRAIN_SOFT = True` to fit the soft-training condition from that same initialization. Its destination must be new.
5. The evaluation cells then generate the JPEG sweep, decoded examples, and ablation summary. A fresh experiment must regenerate its comparison CSVs rather than read old cached results.

The reader can save the new notebook outputs and return the training flags to `False`. Later review should point `REUSE_CHECKPOINT` to the new controlled baseline. The two notebooks contain the full training settings. A new GPU run can differ slightly from the recorded scores.

## Find the Results

The following paths are relative to the project root. The active codec experiment uses `controlled_20261205_181416_907446`.

| Result | Location |
|---|---|
| Restoration model and history | `jpeg_restoration_notebook/runs/spatial_only/` |
| Restoration metrics and examples | `jpeg_restoration_notebook/runs/results/` |
| Shared codec initialization and five fitted conditions | `dnn_compression_notebook/runs/controlled_20261205_181416_907446/` |
| Baseline JPEG Q1–95 comparison | The controlled baseline’s `lambda_0.0001/dense_jpeg_comparison/complete_file_summary.csv` and `complete_file_rd.png` |
| Combined codec test table and plot | `dnn_compression_notebook/runs/ablation_evaluation/test_ablation_summary.csv` and `test_ablation_rd.png` |
| Per-image codec measurements and stored examples | Each condition’s `jpeg_comparison/` folder |

The primary comparison uses complete-file BPP from `file_bytes`. The shared neural checkpoint is excluded. The helper’s DNN `actual_bpp` counts payload bytes, so its original plots use a different rate. The report tables use the complete-file summaries.
