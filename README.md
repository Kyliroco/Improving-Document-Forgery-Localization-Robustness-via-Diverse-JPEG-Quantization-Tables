# DocQT - Improving Document Forgery Localization Robustness via Diverse JPEG Quantization-Tables

Repository containing JPEG quantization tables used for the Real-QT protocol.
Dataset name: DocQT.
Only header-extracted quantization matrices are provided.

[![DOI](https://img.shields.io/badge/DOI-10.1007/978--3--032--36023--6__7-b31b1b)](https://doi.org/10.1007/978-3-032-36023-6_7)
[![Dataset on the Hub](https://img.shields.io/badge/%F0%9F%A4%97%20Hub-DocQT-yellow)](https://huggingface.co/datasets/Kyliroco/DocQT)

## Paper

- Published version (ICDAR 2026, LNCS 16972, pp. 109-126): https://doi.org/10.1007/978-3-032-36023-6_7
- arXiv preprint: https://arxiv.org/abs/2605.19688

## Hugging Face Dataset

- Dataset on Hugging Face Hub: https://huggingface.co/datasets/Kyliroco/DocQT
- Dataset DOI: https://doi.org/10.57967/hf/8906

## Citation

If you use DocQT, this quantization-table repository, or build upon our article, please cite our paper:

```bibtex
@inproceedings{ronfleuxcorail2026docqt,
	title={DocQT: Improving Document Forgery Localization Robustness via Diverse JPEG Quantization Tables},
	author={Ronfleux-Corail, Kylian and Bernard, Guillaume and Coustaty, Micka{\"e}l and Sid{\`e}re, Nicolas},
	booktitle={Document Analysis and Recognition -- ICDAR 2026: 20th International Conference, Vienna, Austria, August 31 -- September 2, 2026, Proceedings, Part I},
	editor={Fink, Gernot A. and Forn{\`e}s, Alicia and Kise, Koichi and Lopresti, Daniel},
	series={Lecture Notes in Computer Science},
	volume={16972},
	pages={109--126},
	year={2027},
	publisher={{Springer Nature Switzerland}},
	doi={10.1007/978-3-032-36023-6_7},
	url={https://doi.org/10.1007/978-3-032-36023-6_7}
}
```

The Springer volume is dated 2027, even though the conference was ICDAR 2026. The preprint remains
available as arXiv:2605.19688, `doi={10.48550/arXiv.2605.19688}`.

## Available quantization tables

- Luminance tables: `quantification_luminance.json`
  - Number of tables: 859
- Chrominance tables: `quantification_chrominance.json`
  - Number of tables: 294

## File format

Both files are stored in JSON for better portability and long-term compatibility.

- Root object: a list of quantization tables
- One table: a flat list of 64 integers
- Table values: integers

In other words, each file follows this structure:

- list[table]
- table = list[64 integer values]

## Example: load DocQT from Hugging Face Hub

```python
from datasets import load_dataset


def load_docqt_from_hub() -> tuple[list[list[int]], list[list[int]]]:
	dataset = load_dataset("Kyliroco/DocQT")

	luminance_split = dataset["luminance"]
	chrominance_split = dataset["chrominance"]

	# The 64-value quantization tables are stored in the "text" column.
	luminance_tables = luminance_split["text"]
	chrominance_tables = chrominance_split["text"]

	return luminance_tables, chrominance_tables


luminance_tables, chrominance_tables = load_docqt_from_hub()
```

Each selected table must be a flat list of 64 integer values before passing
it to Pillow through `qtables`.

## Example: use quantization tables with Pillow JPEG compression

```python
import json
from pathlib import Path
from PIL import Image


def load_quantization_tables(base_dir: str = ".") -> tuple[list, list]:
	base_path = Path(base_dir)

	luminance_tables = json.loads(
		(base_path / "quantification_luminance.json").read_text(encoding="utf-8")
	)
	chrominance_tables = json.loads(
		(base_path / "quantification_chrominance.json").read_text(encoding="utf-8")
	)

	return luminance_tables, chrominance_tables

luminance_tables, chrominance_tables = load_quantization_tables(".")

# Choose the table indices you want to use for compression.
luma_idx = 0
chroma_idx = 0

luma_qtable = luminance_tables[luma_idx]
chroma_qtable = chrominance_tables[chroma_idx]

with Image.open("input.png") as image:
	image = image.convert("RGB")
	image.save(
		"output_custom_qtables.jpg",
		format="JPEG",
		qtables=[luma_qtable, chroma_qtable],
		subsampling="4:2:0",
		optimize=True,
	)

# Note: avoid passing a quality value if you want to keep your custom qtables as-is.
```
