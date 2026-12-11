# Attribution and licenses

The released notebook is ARC3 V2 F1. It adds animation-aware action handling, observation-backed workspace regression checks, and optional pre-action predictions with post-action validation. It also isolates the CPython 3.12 model server from the notebook kernel. Markdown from the upstream notebook is retained for provenance. First-person descriptions in its upstream “About this notebook” cell refer to Daniel Franzen's Milestone 2 release.

| Source | Role |
| --- | --- |
| [Tufa Labs / Jeroen Cottaar, Duck](https://github.com/Tufalabs/duck-harness/tree/7652836) | Duck solver, Python tool interface and TAAF. The [Milestone 1 notebook](https://www.kaggle.com/code/jeroencottaar/taaf-duck-harness-kaggle-share) lists Apache-2.0 and the [original Kaggle source bundle](https://www.kaggle.com/datasets/jeroencottaar/taaf-kaggle-source-share) lists MIT. |
| [Daniel Franzen, Milestone 2](https://github.com/da-fr/arc-agi-3-solution/tree/10882e332d883af3e61616df8c8a17d03a328a75) | Upstream Apache-2.0 harness patch and Kaggle inference setup. A copy of the [upstream license](licenses/Apache-2.0.txt) is included. |
| [Jingshui Fu, ARC3 M2 Solution](https://www.kaggle.com/code/jingshuifu/arc3-m2-solution) | Direct notebook baseline, layered on Franzen's solution. |
| [Lord Han Solo, TAAF Kaggle source v297](https://www.kaggle.com/datasets/lordhansolo/taaf-kaggle-source/versions/297) | Apache-2.0 workspace source adapted in the V2 patch. The notebook retains the provenance declaration in the adapted module. [Kaggle dataset license metadata](https://www.kaggle.com/api/v1/datasets/metadata/lordhansolo/taaf-kaggle-source) |
| [Jakob Brüggen, animation solver](https://www.kaggle.com/code/jakobbrggen/taaf-anim-arc-agi-3-solver) | Reference for treating intermediate animation as feedback. |
| [John Pezzulli, Pennyroyal](https://github.com/jpezzulli/sglang-rtxpro6000/tree/d00d88efc8d6281b12be4f4073126aec95038c55) | Upstream SGLang fork. The inherited notebook credits contributions from Mamy Ratsimbazafy, Gabriel Olympie and Daniel Franzen. |
| [Qwen](https://huggingface.co/Qwen/Qwen3.8-Flash-Next), [Intel AutoRound](https://huggingface.co/Intel/Qwen3.8-Flash-Next-W4A16-AutoRound), [Albucino](https://huggingface.co/albucino/Qwen3.8-Flash-Next-W4A16-FP8PLE) | External model, quantization and drafter. |
| [Astral python-build-standalone](https://github.com/astral-sh/python-build-standalone/releases/tag/20251014) | Optional CPython 3.12.12 runtime input. The expected archive SHA-256 is `c74addcd1b033a6e4d60ead3ab47fcc995569027e01d3061c4a934f363c4a0cf`. |

The repository distributes the notebook and project documentation. Original datasets, source bundles, packaged runtimes, model weights and game environments are obtained separately through their linked sources and retain their respective terms.
