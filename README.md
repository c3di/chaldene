<h1 align="center">Chaldene</h1>

<p align="center">
<a href="https://pypi.org/project/chaldene/"><img src="https://img.shields.io/pypi/v/chaldene.svg" alt="PyPI Package"></a>
<a href="https://youtu.be/xu5FFn5Igi4"><img src="https://img.shields.io/badge/📺_Video-Teaser-red?logo=youtube" alt="Teaser"></a>
<a href="https://youtu.be/arSr3VAsaAg"><img src="https://img.shields.io/badge/📺_Video-Tutorial-red?logo=youtube" alt="Tutorial"></a>
<a href="https://youtu.be/_oGRUvKrpbU"><img src="https://img.shields.io/badge/📺_Video-Use_Cases-red?logo=youtube" alt="Use Cases"></a>
   <a href="https://mybinder.org/v2/gh/c3di/chaldene/HEAD"><img src="https://mybinder.org/badge_logo.svg" alt="Binder"></a>
<a href="./LICENSE"><img src="https://img.shields.io/badge/License-BSD%203--Clause-blue.svg" alt="License"></a>
</p>

<p align="center">
<em>Notebook-Embedded Visual Workflow Authoring for Scientific Image Processing</em>
</p>

<p align="center">
<img src="docs/assets/teaser.png" alt="Chaldene teaser">
</p>

## Key Features

- Low-barrier, drag-and-drop node-based authoring with an explicit, reusable workflow representation
- Image-specific inspection and comparison support, including branching, stepwise views, synchronized viewing, cursor linking, and difference overlays, with intermediate images captured as a visual trace
- Co-locates workflow structure, parameter settings, outputs, and narrative context within a single notebook artifact during authoring

## Installation

### Local Installation

The only external requirement is **OpenJDK 11** (required for
PyImageJ), for example with Conda:

```bash
conda install -c conda-forge "openjdk=11"
```

Then install Chaldene and launch JupyterLab:

```bash
pip install chaldene
jupyter lab
```

### Use Without Local Installation

Chaldene targets practitioners with limited programming experience, so it is
not intended to require manual installation and configuration by each end
user. Instead, it can be provided through preconfigured environments, such as
[Binder](https://mybinder.org/v2/gh/c3di/chaldene/HEAD), managed
JupyterHub/JupyterLab servers, or lab-maintained software images, allowing
practitioners to focus on workflow authoring rather than software
administration.

## Quick Start

1. **Create a new notebook**
   - Click "+" to create a new notebook
   - Add a Visual Code cell from the cell toolbar

2. **Start building workflows**
   - Drag and drop nodes to create your image processing workflows
   - Connect nodes to build workflows
   - Adjust parameters and inspect the outputs to refine the workflows

## Available Nodes

Chaldene provides 113 nodes for image input and output, preprocessing, binary operations, segmentation, measurement, and ImageJ operations. The [node reference](docs/NODES.md) lists every node by the name shown in the search menu, with its category, purpose, and the library function it calls.

- **Missing an operation?** Request it by [opening a GitHub issue](https://github.com/c3di/chaldene/issues).
- **Adding an operation:** define a new node specification in `src/NodeSpec/`; the existing files there serve as templates.
- **Dependency versions:** core dependencies are pinned in `pyproject.toml` (see the [node reference](docs/NODES.md#dependencies-and-version-pins)); when they are updated in a release, the affected node specifications are checked and updated as needed.

For a step-by-step walkthrough, see the [particle-counting tutorial](docs/TUTORIAL.md).

## Examples

📂 **Examples are available in the `use_cases/` folder**

Below are two representative workflows created by users, demonstrating Chaldene's capabilities for interactive image processing:

<p align="center">
<img src="docs/assets/task1.png" alt="Workflow 1: Image Analysis Pipeline" width="70%">
</p>

<p align="center">
<img src="docs/assets/task2.png" alt="Workflow 2: Processing Chain" width="70%">
</p>

## More Features

### Publish to Zenodo

Archive your workflow files or results to [Zenodo](https://zenodo.org) and mint a citable **DOI**, directly from JupyterLab.

1. Create a Zenodo [personal access token](https://zenodo.org/account/settings/applications/tokens/new/) with the `deposit:write` and `deposit:actions` scopes.
2. In the JupyterLab file browser, **right-click the empty area** and choose **Publish to Zenodo**.
3. In the dialog, select one or more files/folders to publish (folders are zipped automatically).
4. Enter your access token, then a title, author(s), and description.
5. All selected items are uploaded to a single Zenodo record and the minted **DOI** is shown when publishing completes.

### Python API

`ChaldeneClient` lets you control VP cells from Python — useful for driving
parameters with `ipywidgets`, running parameter sweeps, or integrating VP
cells into larger notebook workflows.

```python
from chaldene import ChaldeneClient

client = ChaldeneClient()
```

Once a VP cell is visible in the notebook, `client.get_ready_cell_ids()`
returns its ID. From there you can update node inputs and re-run the cell:

```python
cell_id = client.get_ready_cell_ids()[-1]
client.set_input(cell_id, node_id='1', handle_id='in1', value=[0.2, 0.8])
client.run(cell_id)
```

Combine with `ipywidgets.interact` for live parameter control:

```python
import ipywidgets as widgets

@widgets.interact(threshold=widgets.FloatSlider(min=0.0, max=1.0, step=0.05))
def update(threshold):
    ids = client.get_ready_cell_ids()
    if ids:
        client.set_input(ids[-1], '1', 'in1', [threshold, 0.9])
        client.run(ids[-1])
```

See [`api_tutorials/`](api_tutorials/) for full working examples.

## Development

- 📖 [Developer Guide](docs/README_DEVELOP.md) - Setup and development instructions
- 🚀 [Release Guide](docs/RELEASE.md) - Package Build and Release

<!--
## Cite

If you use this package in your research, please cite our paper:

**For the visual programming environment:**
```bibtex
@INPROCEEDINGS{chen2022Chaldene,
  author={Chen, Fei and Slusallek, Philipp and Müller, Martin and Dahmen, Tim},
  booktitle={2022 IEEE Symposium on Visual Languages and Human-Centric Computing (VL/HCC)}, 
  title={Chaldene: Towards Visual Programming Image Processing in Jupyter Notebooks}, 
  year={2022},
  volume={},
  number={},
  pages={1-3},
  doi={10.1109/VL/HCC53370.2022.9832910}}
```
-->
