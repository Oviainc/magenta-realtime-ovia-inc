Picture note: this repository ships no screenshot, banner or logo of its own at the top level (its README carries a test badge only, and the images in its tree are small calibration screens inside one example app), so no picture is added here rather than an invented one.

## Ovia Inc — Magenta RealTime fork

This repository is a fork of [magenta/magenta-realtime](https://github.com/magenta/magenta-realtime), held in the Ovia Inc collection as a reference. Modifications by Ovia Inc: this header (Ovia section, story, and reference note), added December 2026. Upstream code and content are otherwise unchanged from the fork point, except where a later commit says so. All credit for the project belongs to the upstream Magenta authors and contributors; the code licence is Apache-2.0, as recorded in the upstream repository, and the model weights carry their own CC BY 4.0 terms at their own home, as the upstream model cards state.

OVIA is a studio and a lab that designs, builds and runs technology for anyone, in any domain: systems that answer, learn, create, immerse, secure and last, all of it managed end to end. This fork sits on the creation shelf of that work, as the open weights supply line for live music generation that local instruments and media tools build on.

### What this is

Magenta RealTime is a family of open weights models for real time music generation. Magenta RealTime 2 (MRT2) is steered by text, audio prompts and MIDI; Magenta RealTime 3 (MRT3) generates an accompaniment for an input track. The repository carries the Python inference library magenta-rt with JAX and MLX backends, a C++ inference engine for efficient streaming audio generation on Apple Silicon, example applications including a live audio to audio accompaniment app and DAW plugins, and notebooks for the Python API. Three models are offered so far: mrt2_small at 230M parameters, mrt2_base at 2.4B, and mrt3_base at 2.3B; real time streaming targets Apple Silicon, and offline inference also runs on NVIDIA GPUs through the Python library. The model cards live in MODEL.md, and the full documentation sits at the project site linked from the upstream README below.

### Story

Live generation changes what a music tool is: the model answers while the musician is still playing, so the loop between a person and the system closes inside the performance instead of after it. Magenta RealTime is the open weights family that makes that loop available to anyone's product, and its shape matches the OVIA supply rule: the weights are rented supply under open terms, downloaded from their own home, and the value a builder owns is the wrapper, the workflow and the register around them. Sidejam, forked into this collection the same day, is the working proof of that shape on Windows and CUDA. We forked magenta/magenta-realtime in December 2026 to hold the supply line itself in the collection: the inference library, the C++ streaming engine and the example apps, studied as the base for live audio work in the media and creation lanes. The code stays upstream work under Apache-2.0 and the weights under their own CC BY 4.0 terms; the fork claims nothing beyond curation, study and reference use.

### What we hold it for

- The open weights supply line for live music generation: MRT2 for steered generation, MRT3 for accompaniment of an input track.
- The magenta-rt inference library and the C++ streaming engine as the study base for real time audio products.
- The example applications, including the live audio to audio app and the DAW plugins, as working patterns for wrapping the models.
- The model cards and stated hardware table as the factual ground for what each model needs to run in real time.

### Version française — section Ovia

Ce dépôt est un fork de [magenta/magenta-realtime](https://github.com/magenta/magenta-realtime), conservé dans la collection Ovia Inc comme référence. Modifications par Ovia Inc : cet en-tête, ajouté en décembre 2026. Le code et le contenu en amont sont par ailleurs inchangés par rapport au point de fork. Tout le crédit du projet revient aux auteurs et contributeurs Magenta en amont; la licence du code est Apache-2.0, telle qu'enregistrée dans le dépôt en amont, et les poids des modèles portent leurs propres conditions CC BY 4.0. Nous conservons Magenta RealTime, la famille de modèles à poids ouverts pour la génération musicale en temps réel (MRT2 guidé par texte, audio et MIDI, MRT3 qui génère un accompagnement pour une piste d'entrée), comme ligne d'approvisionnement ouverte pour les instruments locaux et les outils média qui se construisent dessus.

### Versión en español — sección Ovia

Este repositorio es un fork de [magenta/magenta-realtime](https://github.com/magenta/magenta-realtime), conservado en la colección de Ovia Inc como referencia. Modificaciones de Ovia Inc: este encabezado, añadido en diciembre de 2026. El código y el contenido originales permanecen por lo demás sin cambios desde el punto de fork. Todo el crédito del proyecto corresponde a los autores y colaboradores de Magenta; la licencia del código es Apache-2.0, según consta en el repositorio original, y los pesos de los modelos llevan sus propios términos CC BY 4.0. Conservamos Magenta RealTime, la familia de modelos de pesos abiertos para la generación musical en tiempo real (MRT2 guiado por texto, audio y MIDI, MRT3 que genera un acompañamiento para una pista de entrada), como la línea de suministro abierta sobre la que se construyen los instrumentos locales y las herramientas de medios.

---
# Magenta RealTime

[![CLI Tests](https://github.com/magenta/magenta-realtime/actions/workflows/cli_tests.yml/badge.svg)](https://github.com/magenta/magenta-realtime/actions/workflows/cli_tests.yml)

> [!NOTE]
> **Pre-built Apps & Plugins: [MRT2](https://magenta.withgoogle.com/mrt2) and [MRT3](https://magenta.withgoogle.com/mrt3).**

Magenta RealTime is a family of open-weights models for real-time music generation:
Magenta RealTime 2 (MRT2) is steered by text, audio prompts, and MIDI, and Magenta RealTime 3 (MRT3)
generates an accompaniment for an input track. See [MODEL.md](MODEL.md) for the model cards. 

This project contains:
* Open-weights models ([MRT2](https://huggingface.co/google/magenta-realtime-2), [MRT3](https://huggingface.co/google/magenta-realtime-3))
* A [Python library](docs/inference.md) `magenta-rt` for inference with JAX and MLX backends
* A [C++ inference engine](core/README.md) `magentart::core` for efficient streaming audio generation on Apple Silicon MacBooks
* A suite of [example applications](examples/README.md) built on the inference engine.

Use this project to run inference, build a DAW plugin, or embed the model into new applications of your imagination.
Future updates will support supervised fine-tuning.

📖 **Full documentation:** https://magenta.github.io/magenta-realtime/
(or build it locally — see [`docs/README.md`](docs/README.md)).

> [!NOTE]
> **Looking for Magenta RealTime v1?** The original model and code have been moved to the [`v1_legacy`](https://github.com/magenta/magenta-realtime/tree/v1_legacy) branch.

## Repo Highlights

- `magenta_rt/` — Python inference library (JAX / MLX backends).
- `core/` — C++ inference library (`magentart::core`).
- `examples/hello_a2a/` — an app for live audio-to-audio accompaniment (MRT3).
- `examples/mrt2/auv3/` — All-in-one AUv3 plugin for DAWs (MRT2).
- `examples/mrt2/standalone/` — All-in-one standalone macOS app (MRT2).
- `examples/jam/` — App for exploring note control (MRT2).
- `examples/collider/` — App for exploring prompt space (MRT2).
- `examples/python/` — Python audio-to-audio examples: `a2a_file_to_file.py` and `a2a_live.py` (MRT3).
- `notebooks/` — `mrt2_inference_demo.ipynb` and `mrt3_inference_demo.ipynb` for trying the Python API.

## Hardware requirements

**Real-time streaming** requires **Apple Silicon** (M-series). We offer three models so far:

- **`mrt2_small`** (230M parameters) — MIDI model, runs real-time on any Apple Silicon Mac, including Air models.
- **`mrt2_base`** (2.4B parameters) — MIDI model, higher quality; requires a Pro/Max chip for real-time streaming.
- **`mrt3_base`** (2.3B parameters) — A2A model, higher quality; requires a Pro/Max chip for real-time streaming.

The table below shows which devices support **real-time streaming** (generating audio faster than playback):

| Device | `mrt2_small` (230M) | `mrt2_base` (2.4B) | `mrt3_base` (2.3B) |
|---|---|---|---|
| M5 Max | ✅ | ✅ | ✅ |
| M3 Max | ✅ | ✅ | ✅ |
| M2 Max | ✅ | ✅ | ✅ |
| M4 Pro | ✅ | ✅ | ✅ |
| M2 Pro | ✅ | ❌ | ❌ |
| M1 Pro | ✅ | ❌ | ❌ |
| M4 Air | ✅ | ❌ | ❌ |
| M3 Air | ✅ | ❌ | ❌ |
| M1 Air | ✅ | ❌ | ❌ |

> **Note:** All models can also run **offline (non-real-time) inference** on any Apple Silicon Mac or NVIDIA GPU via the Python library. See more details on [`docs/models.md`](docs/models.md).

## Quickstart on Apple Silicon

```bash
# Install uv if you haven't and create a venv
curl -LsSf https://astral.sh/uv/install.sh | sh
uv venv --python 3.12
source .venv/bin/activate

# Install dependencies (Python dev)
uv pip install "magenta-rt[mlx]"

# Download resources: style model and codec model
# (i.e., MusicCoCa and SpectroStream)
mrt models init
# Download the streaming model you want to use
mrt models download
# Generate 4 seconds of music (change to `mrt2_small` for small model)
mrt mlx generate --prompt "disco funk" --duration 4.0 --model=mrt2_base

# Audio-to-audio: generate an accompaniment for a track (see docs/audio_to_audio.md)
mrt models init --a2a
mrt models download mrt3_base --a2a
mrt mlx generate --model=mrt3_base --input-audio song.wav --prompt "flute" --role bass -o out.wav
```

### Python Development

For local development, clone the repo instead of installing from PyPI:

```bash
git clone https://github.com/magenta/magenta-realtime.git
cd magenta-realtime
uv pip install -e ".[mlx]"
```

### C++ App Development

To get started building C++ apps, perform the following setup:

```bash
# Install dependencies
uv pip install "cmake<3.28"
cmake . -B build

# Build hello_mrt2, a basic command-line interface (MRT2)
cmake --build build --target hello_mrt2 -j10
./build/examples/hello_mrt2/hello_mrt2 \
    ~/Documents/Magenta/magenta-rt-v3/models/mrt2_base/mrt2_base.mlxfn \
    ~/Documents/Magenta/magenta-rt-v3/resources \
    100 \
    --prompt "ambient pads with sub bass"

# Build and install the MRT3 - Hello A2A app (MRT3) to ~/Applications
cmake --build build --target deploy_mrt3_hello_a2a -j10
```

See the full documentation:

- [Installation](docs/installation.md)
- [Models & checkpoints](docs/models.md)
- [Inference](docs/inference.md)
- [Audio-to-audio](docs/audio_to_audio.md)
- [Apps](docs/apps/index.md)
- [Exporting models](docs/exporting.md)
- [Latency benchmark](docs/benchmark.md)
- [Testing](docs/testing.md)

## Other resources

- [MRT2 Get Started](https://magenta.withgoogle.com/mrt2)
- [MRT2 Blog Post](https://magenta.withgoogle.com/magenta-realtime-2)
- [MRT2 Hugging Face](https://huggingface.co/google/magenta-realtime-2)
- [MRT3 Get Started](https://magenta.withgoogle.com/mrt3)
- [MRT3 Blog Post](https://magenta.withgoogle.com/magenta-realtime-3)
- [MRT3 Hugging Face](https://huggingface.co/google/magenta-realtime-3)

## License

The code is licensed under [Apache 2.0](LICENSE) and the model weights under
[Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/legalcode).
See the terms of use in the model cards ([MRT2](MODEL-MRT2.md#terms-of-use),
[MRT3](MODEL-MRT3.md#terms-of-use)).

## Citing this work

Please cite our previous [technical report](https://arxiv.org/abs/2508.04651):

**BibTeX:**

```
@inproceedings{gdmlyria2025live,
    title={Live Music Models},
    author={Caillon, Antoine and McWilliams, Brian and Tarakajian, Cassie and Simon, Ian and Manco, Ilaria and Engel, Jesse and Constant, Noah and Li, Pen and Denk, Timo I. and Lalama, Alberto and Agostinelli, Andrea and Huang, Anna and Manilow, Ethan and Brower, George and Erdogan, Hakan and Lei, Heidi and Rolnick, Itai and Grishchenko, Ivan and Orsini, Manu and Kastelic, Matej and Zuluaga, Mauricio and Verzetti, Mauro and Dooley, Michael and Skopek, Ondrej and Ferrer, Rafael and Borsos, Zal{\'a}n and van den Oord, {\"A}aron and Eck, Douglas and Collins, Eli and Baldridge, Jason and Hume, Tom and Donahue, Chris and Han, Kehang and Roberts, Adam},
    booktitle={NeurIPS Creative AI},
    year={2025}
}
```
