# SumerianLanguageTranslator

This project performs machine translation from Sumerian transliteration into Russian using the seq2seq models

## Project Contents

- `train.py` - trains the model from a YAML config.
- `compute_metrics.py` - evaluates a trained model on the test set (BLEU and chrF).
- `inference.py` - runs inference for a single transliteration input.
- `configs/train_t5.yaml` - base config for training and evaluation.
- `configs/train_t5_with_augmented_dataset.yaml` - config for training with an augmented dataset.

## Dataset

The project uses a CSV dataset with the following columns:

- `transliteration` - Sumerian transliteration (model input),
- `translation` - Russian translation (target text),
- `literature_source` - text source metadata.

Typical files:

- `datasets/train.csv` - training split,
- `datasets/test.csv` - test split.

### Important: Dataset Privacy

The dataset is **private**.  
To request access, email: **max.physmath.05@gmail.com**.

## Environment Setup

This project uses `uv` for dependency management and script execution.

```bash
uv sync
```

## Training (`train.py`)

The script reads a config file, loads training data, optionally aligns sentence pairs, tokenizes examples, and runs `Seq2SeqTrainer`.

### Base training run

```bash
uv run train.py --config configs/train_t5.yaml
```

### Training with augmented dataset

```bash
uv run train.py --config configs/train_t5_with_augmented_dataset.yaml
```

After training, the model and tokenizer are saved to `model.output_dir` from the config.

## Metrics Computation (`compute_metrics.py`)

The script loads the saved model from `model.output_dir`, generates predictions for `data.test_path`, and computes:

- `BLEU`
- `chrF`

Results are saved as JSON to `metrics.output_path` and also printed to stdout.

```bash
uv run compute_metrics.py --config configs/train_t5.yaml
```

For the augmented experiment:

```bash
uv run compute_metrics.py --config configs/train_t5_with_augmented_dataset.yaml
```

## Single-Input Inference (`inference.py`)

The script loads a model from `model.output_dir` and translates one input string passed via `--transliteration`.

```bash
uv run inference.py \
  --config configs/train_t5.yaml \
  --transliteration "dug4-ga-ni-ta jictukul-zu hul-a mu-ni-in-tag"
```

The command prints a single translation string.

## Config Structure

Main YAML sections:

- `data` - dataset paths, column names, source prefix, seed, validation split;
- `model` - base model, output directory, max sequence lengths;
- `training` - training hyperparameters (`epochs`, `batch_size`, `lr`, `eval/save` strategies);
- `generation` - generation parameters (`max_length`, `num_beams`);
- `metrics` - path for saved metrics JSON.
