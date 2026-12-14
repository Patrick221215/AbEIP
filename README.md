# AbEIP: Interface-aware potential learning for score-based antibody design

![AbEIP Logo](./figures/overview.jpg)

AbEIP is a score-based framework for antibody CDR sequence--structure design. It learns an invariant relative interface potential, \(\Psi_\phi(\mathcal C)\), on a sparse CDR--epitope graph. The shared scalar is supervised by native-referenced potential alignment and RMSD-calibrated confidence supervision. These objectives provide training-time interface supervision without experimental affinity labels; the reverse-time sequence--structure generation procedure is retained.

## Installation

### Environment

Clone the repository and create the Conda environment:

```bash
git clone https://github.com/Patrick221215/AbEIP.git
cd AbEIP

conda env create -f environment.yml
conda activate abx
```

The environment file specifies the software versions used by the project. PyRosetta is required only for optional structure relaxation and Rosetta-based interface-energy evaluation; it is not required for ordinary model inference. Install PyRosetta separately by following the instructions at [PyRosetta](https://www.pyrosetta.org/).

## Data preparation

### SAbDab structures

Antibody--antigen structures and their summary files can be obtained from [SAbDab](https://opig.stats.ox.ac.uk/webapps/sabdab-sabpred/sabdab/). The archive and summary files are available at:

- [SAbDab structures](https://opig.stats.ox.ac.uk/webapps/sabdab-sabpred/sabdab/archive/all/)
- [SAbDab summary files](https://opig.stats.ox.ac.uk/webapps/sabdab-sabpred/sabdab/summary/all/)

Create the data directories and extract the PDB structures so that `data/pdb` contains the individual PDB files:

```bash
mkdir -p data/pdb data/npz data/splits
unzip all_structures.zip -d data/pdb
```

Preprocess the structures into the `.npz` format:

```bash
python preprocess_data.py \
    --cpus 100 \
    --summary_file ./data/sabdab_summary_all.tsv \
    --data_dir ./data/pdb \
    --output_dir ./data/npz \
    --data_mode pdb
```

`--data_dir` must point to the directory containing the extracted PDB files. Adjust the summary-file and structure paths if the downloaded archive has a different directory layout.

### RAbD test index and train/validation splits

The inference script reads a newline-delimited index file. Each line identifies one complex using the `PDBID_H_L_ANTIGEN` naming convention, without the `.npz` suffix.

The repository includes `test_radb_data/test.idx` as a minimal example index for a smoke test. It contains one entry and is **not** the complete RAbD test set. To reproduce the benchmark experiments, provide the full RAbD test index used in the study.

Filter the RAbD index to retain entries that have corresponding preprocessed `.npz` files:

```bash
python abx/data/filter_rabd_test_by_npz.py \
    --npz_dir ./data/npz \
    --rabd_idx_dymean ./data/RAbD_test.idx \
    --out_idx ./data/RAbD_test.idx
```

To construct training and validation indices while excluding RAbD benchmark clusters, use:

```bash
python abx/data/build_train_val_idx.py \
    --npz_dir ./data/npz \
    --rabd_idx ./data/RAbD_test_abx.idx \
    --out_dir ./data/splits \
    --valid_ratio 0.1 \
    --min_seq_id 0.4 \
    --seed 42
```

Before running this split script, check `MMSEQS_BIN` near the top of `abx/data/build_train_val_idx.py` and set it to the path of your local MMseqs2 executable. The script uses MMseqs2 for CDR-H3 sequence clustering.

## Pre-trained models and external weights

Two AbEIP checkpoints are provided:

1. **AbEIP H3** -- trained for targeted CDR-H3 design.
   - [Download checkpoint](https://drive.google.com/file/d/19ebTZQl0Jd4TikwQpK6Lkbw26y-moksE/view?usp=drive_link)
   - Save as `./trained_model/AbEIP_h3.ckpt`.
   - Use `config/config_data_feature.json` and the H3 inference model configuration.

2. **AbEIP six-CDR** -- trained for joint H1--H3 and L1--L3 co-design.
   - [Download checkpoint](https://drive.google.com/file/d/1FZ9h2K8M1u38VL-FGUFNv6hVKvJn7bja/view?usp=drive_link)
   - Save as `./trained_model/AbEIP_6cdr.ckpt`.
   - Use `config/config_data_feature_cdr.json` and `config/config_model.json`.

The model configurations use the 36-layer, 3-billion-parameter ESM-2 checkpoint. Download it from the official [ESM repository](https://github.com/facebookresearch/esm):

- [ESM-2 `esm2_t36_3B_UR50D.pt`](https://dl.fbaipublicfiles.com/fair-esm/models/esm2_t36_3B_UR50D.pt)

Save the file as:

```text
./trained_model/esm2_t36_3B_UR50D.pt
```

The current embedding code loads ESM-2 representations directly; a separate ESM contact-regression checkpoint is not required.

**Configuration paths:** `config_model.json` and `config_model_cdr.json` use the repository-relative ESM-2 path shown above. Before training, also check the `model_path` entry in `config/config_model.json` (and in any alternative model configuration you select) and update it to `./trained_model/esm2_t36_3B_UR50D.pt` if it still contains a path from the original development environment.

## Usage

### Training

The repository provides `train_ema_interface.sh` as the training launcher. Before training, edit `train_ema.json` so that its paths point to the local repository and prepared data. At minimum, check these entries:

```json
{
  "model_config": "./config/config_model.json",
  "model_features": "./config/config_data_feature.json",
  "data_dir": "./data/npz",
  "train_idx": "./data/splits/train.idx",
  "val_idx": "./data/splits/val.idx",
  "output_dir": "./output"
}
```

Retain the other optimization and batch-size settings in `train_ema.json` unless a different training setup is intended. Then launch training on one GPU:

```bash
GPU=0 bash train_ema_interface.sh train_ema.json
```

For multiple GPUs, provide the physical GPU IDs as a comma-separated list, for example:

```bash
GPU=0,1 bash train_ema_interface.sh train_ema.json
```

### Targeted CDR-H3 design on RAbD

For a quick smoke test, use the included one-entry index:

```bash
CUDA_VISIBLE_DEVICES=0 python inference.py \
    --model ./trained_model/AbEIP_h3.ckpt \
    --model_features ./config/config_data_feature.json \
    --model_config ./config/config_model.json \
    --batch_size 1 \
    --num_samples 100 \
    --name_idx ./test_radb_data/test.idx \
    --data_dir ./data/npz \
    --output_dir ./output/H3_test \
    --mode design
```

For the full RAbD benchmark, replace `./test_radb_data/test.idx` with the prepared full index, for example `./data/RAbD_test.idx`.

### Joint six-CDR co-design

Use the six-CDR checkpoint and matching feature/model configurations:

```bash
CUDA_VISIBLE_DEVICES=0 python inference.py \
    --model ./trained_model/AbEIP_6cdr.ckpt \
    --model_features ./config/config_data_feature.json \
    --model_config ./config/config_model.json \
    --batch_size 1 \
    --num_samples 100 \
    --name_idx ./data/RAbD_test.idx \
    --data_dir ./data/npz \
    --output_dir ./output/RAbD_6CDR_design \
    --mode design
```

### CDR-H3 refinement

CDR-H3 refinement is run with `inference.py` in `optimize` mode:

```bash
CUDA_VISIBLE_DEVICES=0 python inference.py \
    --model ./trained_model/AbEIP_h3.ckpt \
    --model_features ./config/config_data_feature.json \
    --model_config ./config/config_model.json \
    --batch_size 1 \
    --num_samples 100 \
    --name_idx ./data/RAbD_test.idx \
    --data_dir ./data/npz \
    --output_dir ./output/RAbD_H3_refinement \
    --mode optimize
```

The perturbation/denoising horizons are controlled by `optimize_steps` in the `make_diffuser_features` section of `config/config_data_feature.json`. The checked-in configuration lists `[2, 4, 8, 16, 32, 64]`; include `100` when reproducing the full set of horizons reported in the paper. The `generate_area` setting controls the region being perturbed.

### Design from an antibody--antigen PDB complex

To design CDR-H3 for a supplied antibody--antigen complex, use `design.py` and provide the path to the input PDB:

```bash
CUDA_VISIBLE_DEVICES=0 python design.py \
    --model ./trained_model/AbEIP_h3.ckpt \
    --model_features ./config/config_data_feature.json \
    --model_config ./config/config_model.json \
    --batch_size 1 \
    --num_samples 100 \
    --pdb_file ./path/to/antibody_antigen_complex.pdb \
    --output_dir ./output/custom_complex \
    --mode design
```

The input PDB must contain the antibody heavy chain, light chain, and antigen chain(s), with the chain and residue information required by the preprocessing pipeline.

## Structure relaxation and metric calculation

### Relaxation

To relax generated structures with PyRosetta, run:

```bash
python relax_pdb.py \
    --input_dir ./output/H3_smoke_test/design \
    --cpus 8 \
    --generate_area H3
```

The script writes the relaxed results to a sibling directory whose name ends in `_relaxed`. Use `--generate_area cdrs` for relaxation over all CDRs.

### Per-structure metrics and Rosetta interface energy

Run:

```bash
python eval_metric.py \
    --data_dir ./output/H3_smoke_test/design_relaxed \
    --cpus 8 \
    --energy
```

The script writes `evaluation_results.csv` in the supplied directory. It reports per-loop AAR and RMSD. With `--energy`, it additionally records the generated and reference Rosetta interface energies (`dG_gen` and `dG_ref`) and their difference (`ddG = dG_gen - dG_ref`). The IMP percentage is obtained by aggregating the fraction of generated structures for which `dG_gen < dG_ref`, consistent with the definition in the paper. The `--energy` option requires PyRosetta.

## Reproducing the paper metrics

The main paper reports targeted CDR-H3 design, joint six-CDR co-design, CDR-H3 refinement trajectories, and objective ablations.

- **Table 1 -- Targeted CDR-H3 design:** the AAR, CAAR, RMSD, TM-score, lDDT, and DockQ results follow the dyMEAN evaluation protocol and its evaluation scripts.
- **Table 2 -- Joint six-CDR co-design:** per-loop AAR and RMSD are computed with `eval_metric.py`; complex-level CAAR, TM-score, lDDT, and DockQ follow the dyMEAN evaluation pipeline.
- **Table 3 -- CDR-H3 refinement trajectories:** per-loop AAR and RMSD are computed with `eval_metric.py`; IMP is derived from the Rosetta interface-energy comparisons; DockQ follows the dyMEAN docking/evaluation pipeline.
- **Table 4 -- Ablation study:** AAR and RMSD are computed with `eval_metric.py`; IMP is derived from the Rosetta interface-energy comparisons; DockQ follows the dyMEAN docking/evaluation pipeline.

The dyMEAN evaluation code is maintained in the [dyMEAN repository](https://github.com/THUNLP-MT/dyMEAN). Follow the alignment, residue-numbering, and complex-preparation conventions described in the paper when comparing results across methods.
