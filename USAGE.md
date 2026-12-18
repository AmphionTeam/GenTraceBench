# Using GenTraceBench

## 1. Request access and download

Request access on https://huggingface.co/datasets/wli3221134/GenTrace and wait for manual approval. Log in using a token belonging to the approved account. Do not put tokens in shared notebooks or command histories.

```bash
pip install -U huggingface_hub
hf auth login
hf download wli3221134/GenTrace --repo-type dataset --local-dir GenTraceBench
python GenTraceBench/scripts/gentrace.py stats --root GenTraceBench
python GenTraceBench/scripts/gentrace.py extract --root GenTraceBench
```

Extraction preserves the original relative paths under `GenTraceBench/audio/`. The helper requires Python 3.10 or later and only the standard library. It checks archive and per-file SHA-256 hashes and refuses to overwrite a different existing file.

The archives are uncompressed TAR files containing the original WAV bytes. Downloading and retaining both archives and extracted audio requires approximately twice the archive storage size. No resampling, normalization, trimming, or quality filtering is performed for this release.

To download just one generator variant and the supporting files:

```python
from huggingface_hub import snapshot_download

snapshot_download(
    repo_id="wli3221134/GenTrace",
    repo_type="dataset",
    local_dir="GenTraceBench",
    allow_patterns=[
        "README.md", "USAGE.md", "SOURCE_NOTES.md", "SHA256SUMS",
        "metadata/*", "protocols/*", "splits/*", "scripts/*",
        "archives/cosyvoice2_base.tar",
    ],
)
```

```bash
python GenTraceBench/scripts/gentrace.py extract --root GenTraceBench --variant cosyvoice2_base
python GenTraceBench/scripts/gentrace.py verify --root GenTraceBench --variant cosyvoice2_base
```

Use a read token after access is approved; write permission is not needed for download. To make an experiment reproducible, pass a specific repository commit as `revision=` to `snapshot_download` and record it with your results.

## 2. Layout and sample metadata

```text
GenTraceBench/
  archives/                  # one original-audio TAR file per variant
  metadata/
    samples.csv              # all 49,728 synthetic utterances
    variants.json            # 16 variants and original relative directories
    release.json             # measured counts, formats, duration, and audit results
    archive_sha256.json      # original archive checksums
    duplicate_audio.json     # identical decoded audio, if any; nothing silently removed
  protocols/
    train.csv                # 5 foundation variants only
    validation.csv           # 5 foundation variants only
    test.csv                 # all 16 variants, held-out prompt IDs only
    unused.csv               # adaptation/data-control train/validation prompts; not used by paper protocol
  splits/
    train.txt                # original 1,035 prompt paths, unchanged
    valid.txt                # original 517 prompt paths, unchanged
    test.txt                 # original 1,556 prompt paths, unchanged
  scripts/gentrace.py
  audio/                     # created locally by extraction, not downloaded separately
    CosyVoice2/Pre-training/seedtts_en/...
    CosyVoice2/Post-training/DPO/seedtts_zh/...
    ...
```

`path` is relative to the extracted audio root, not an absolute server path. `prompt_id` retains the language prefix and the original source filename stem. It is a prompt/example identifier, **not a verified speaker identity**.

Important columns in `metadata/samples.csv`:

| Column | Meaning |
|---|---|
| `sample_id` | Unique identifier: variant ID plus prompt ID |
| `path` | Original relative audio path |
| `variant_id` | One of 16 specific generator conditions |
| `generator_family`, `family_id` | Five-way attribution target |
| `adaptation` | Paper-facing condition name |
| `is_foundation` | 1 for a foundation generator used to train the forensic system |
| `is_synthetic` | Always 1 in the audio distributed here |
| `prompt_id`, `language` | Matched source example and language (`en` or `zh`) |
| `prompt_split` | Original prompt partition: train, validation, or test |
| `protocol_split` | Actual paper use: train, validation, test, or unused |
| `archive` | TAR file containing the audio |
| `sample_rate`, `channels`, `frames`, `duration_seconds` | Measured source-audio properties |
| `size_bytes`, `sha256` | Original encoded WAV size and checksum |
| `pcm_sha256` | Audit hash of sample rate, channels, frames, and decoded little-endian float32 samples |

### Do not train on all rows whose prompt_split is train

The full corpus retains parallel prompts across all 16 variants. The paper trains forensic models on only the five foundation variants, with adaptations withheld. Therefore, use **`protocol_split`** or the ready-made `protocols/*.csv` files:

| Protocol partition | Synthetic utterances |
|---|---:|
| train | 5,175 |
| validation | 2,585 |
| test | 24,896 |
| unused by the paper protocol | 17,072 |
| total distributed | 49,728 |

The original prompt partitions are preserved exactly. They are not a claim of speaker-disjointness: prompt IDs are disjoint, but speaker independence has not been established by this release audit.

### Load a partition

```python
import csv
from pathlib import Path

root = Path("GenTraceBench")
with (root / "protocols/train.csv").open(newline="") as f:
    samples = list(csv.DictReader(f))

row = samples[0]
audio_path = root / "audio" / row["path"]
family_label = int(row["family_id"])
synthetic_label = int(row["is_synthetic"])
```

For waveform loading, install `soundfile` and use `soundfile.read(audio_path)`. The corpus preserves native sample rates. The paper's forensic systems use 16 kHz; resample at model input if required, without replacing the released originals.

The optional Hugging Face `datasets` interface loads the same **metadata**, not embedded audio:

```python
from datasets import load_dataset

partitions = load_dataset("wli3221134/GenTrace", "paper_protocol", token=True)
assert len(partitions["train"]) == 5175
```

Download and extract the audio archives separately. The CSV `path` field points to the extracted file under your audio root.

## 3. Three forensic tasks

### Binary detection

Use the foundation rows in `protocols/train.csv` and the corresponding real recordings as training data. Use the validation partition for model selection and the test partition for reporting results. Label synthetic audio as 1 and bona fide audio as 0.

**Real recordings are not bundled in this release.** Obtain the Seed-TTS evaluation source data separately, under its applicable terms, and follow `SOURCE_NOTES.md`. Synthetic files alone cannot reproduce a complete binary-detection evaluation or a pooled real-versus-fake EER.

### Closed-set source attribution

Train a five-way classifier using these fixed labels:

| family_id | generator_family |
|---:|---|
| 0 | CosyVoice2 |
| 1 | F5-TTS |
| 2 | FlexiVoice |
| 3 | MaskGCT |
| 4 | Vevo2 |

All descendants keep their family label: for example, CosyVoice2 SFT is still class 0. Report accuracy separately for each `variant_id`; do not treat all 16 variants as 16 training classes when claiming the paper's protocol.

### Open-set verification

The paper trains a verifier on the five foundation families and evaluates its behavior on held-out generator variants. Its generator-condition labels are distinct from the five attribution labels. Keep `variant_id` and `family_id` separate: two variants of one family are not interchangeable condition labels.

For multi-shot experiments, explicitly report the number of enrollment and query utterances, how they are sampled, the positive/negative definition, and the score aggregation rule. The paper averages embeddings over N utterances on each side before cosine scoring and reports EER.

This release provides the audio and original prompt partitions, **not the exact random verification trials or trained forensic checkpoints used in the paper**. Do not present newly sampled trial lists as the original paper trials or expect bit-identical EER from the dataset alone. Freeze and publish your own trial list, avoid overlapping enrollment/query audio where your protocol requires independence, and record its random seed.

## 4. Paper-result settings

The camera-ready paper distinguishes the early-training detection/attribution results in Table 1 from validation-selected checkpoints used in later analyses. Dataset partitions do not change between these settings. Training checkpoints, trial sampling, preprocessing, and random seeds still matter for numerical reproduction.

The five foundation generators are CosyVoice2 pre-trained, F5-TTS pre-trained, FlexiVoice pre-trained, MaskGCT pre-trained, and Vevo2 pre-trained on Emilia. The Emilia+SingNet and SingNet-only Vevo2 conditions are evaluation controls, not extra forensic training classes.

## 5. Integrity checks

```bash
python GenTraceBench/scripts/gentrace.py verify --root GenTraceBench --sample 100
python GenTraceBench/scripts/gentrace.py verify --root GenTraceBench
```

The first command is a deterministic spot check; the second checks every extracted synthetic file. Release-time validation decoded every WAV and recorded checksums without altering the waveform. See `metadata/release.json` for measured formats, durations, and any duplicate-audio findings.
