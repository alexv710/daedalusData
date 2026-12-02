# DaedalusData

DaedalusData is an open-source tool for the exploration, visualization, and labeling of scientific image collections. It helps researchers and data scientists find structure in an image dataset and turn what they find into labels.

**Scope: 2D images only.** DaedalusData works on collections of single 2D raster images (PNG, JPEG), one file per item. It does not read 3D volumes, DICOM, NIfTI, image stacks or multi-page TIFFs; such data has to be sliced or rendered to 2D images first.

**Designed for researchers by researchers**: if you can install Docker and run a Jupyter notebook, you can use DaedalusData. The web interface, the Jupyter server and all dependencies come in one container, so there is no web application to build or host, no database to set up and no Python environment to manage. The provided notebooks run as they are; you only write Python if you want to change how features or projections are computed. Everything runs locally, and your data stays on your machine.

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)

![DaedalusData Screenshot](docs/analysis-page.png)

<br>

![Data Preparation](docs/index-page.gif)

## Features

- **Image Exploration**: Browse and interact with collections of 2D images in a web-based interface
- **Dimensionality Reduction**: Visualize high-dimensional data in intuitive 2D projections using Three.js
- **Metadata Exploration**: Analyze and filter images based on metadata attributes using bar charts and violin plots
- **Labeling**: Create and maintain multiple label alphabets for image classification
- **Label-Informed Projections**: Recompute a projection with a label alphabet included, so the layout reflects the labels assigned so far
- **Jupyter Integration**: Perform feature extraction and analysis with template notebooks
- **Fully Dockerized**: Simple setup and deployment with Docker Compose
- **Extensible Architecture**: Mount directories for easy data interchange with other tools

## Architecture

DaedalusData combines a Nuxt.js frontend with Jupyter notebooks for analysis and feature extraction. The entire application is containerized with Docker, providing a consistent environment across different systems.

```
DaedalusData/
├── frontend/         # Nuxt.js frontend application
├── notebooks/        # Jupyter notebooks for analysis
├── data/             # Data files (mounted volume)
│   ├── images/       # PNG image files
│   ├── metadata/     # JSON metadata
│   ├── features/     # Extracted features (CSV/NPZ)
│   ├── projections/  # Dimensionality reduction results
│   └── labels/       # Label alphabets and assignments
```

## Getting Started

DaedalusData runs in a container, so the only prerequisites are:

1. **Docker** - [Installation Guide](https://docs.docker.com/get-docker/)
2. **Docker Compose** - [Installation Guide](https://docs.docker.com/compose/install/)

That's it! Everything else runs inside Docker, so you don't need to worry about dependencies, Python versions, or library conflicts.

### Supported Platforms

DaedalusData ships as Linux containers, so it runs on any host where Docker (or Podman) can run Linux containers:

| Platform | Status |
|----------|--------|
| Linux (x86_64) | Tested in CI on every commit |
| macOS (Apple silicon), Docker Desktop or Podman | Tested manually during development |
| Windows 10/11, Docker Desktop with WSL 2 backend | Expected to work, not regularly tested |
| Windows containers | Not supported |

Notes for Windows:

- Docker Desktop must run in Linux container mode with the [WSL 2 backend](https://docs.docker.com/desktop/features/wsl/) (the default on current versions). Windows container mode will fail with a manifest error, since no Windows images are published.
- Clone and run the project from inside the WSL 2 filesystem (e.g. `~/daedalusData` in your Ubuntu distribution) rather than a Windows path like `C:\Users\...`. Bind mounts of Windows paths are slow and are the most common source of startup failures.
- If you hit a problem on a platform listed above, please [open an issue](https://github.com/alexv710/daedalusData/issues) with your OS and Docker version.

### Quick Start

#### 1. Clone & Launch

```bash
git clone https://github.com/alexv710/daedalusData.git
cd daedalusData
docker compose up -d
# or
podman-compose up -d
```

This starts two services:
- **Frontend** → [http://localhost:3000](http://localhost:3000)
- **Jupyter Lab** → [http://localhost:8888](http://localhost:8888)

The first start builds the image and installs the frontend dependencies inside the container, which can take several minutes. Jupyter is usually reachable first; the frontend only answers once its dependencies are installed and the dev server is up. Follow the progress with `docker compose logs -f app` (or `podman compose logs -f app`). Later starts are much faster.

#### 2. Prepare Sample Data

Open Jupyter at **[http://localhost:8888](http://localhost:8888)** and run the following notebooks in order:

| Notebook | Purpose | Output |
|----------|---------|--------|
| `load_demo_dataset.ipynb` | Download sample dataset | `data/images/` & `data/metadata/` |
| `feature_extraction.ipynb` | Extract image and metadata features | `data/features/` |
| `Dimensionality_Reduction.ipynb` | Compute 2D projections, including label-informed ones once labels exist | `data/projections/` |

> **Tip:** Run all cells in each notebook sequentially before moving to the next. If a notebook is run too early, it stops and names the notebook to run first.

#### 3. Generate Atlas & Explore

1. Open the frontend at **[http://localhost:3000](http://localhost:3000)**
2. Verify that images, metadata, features, and projections show as loaded:

   ![DaedalusData Status](docs/status.png)

3. Click **`GENERATE ATLAS`** to create an optimized image atlas for fast loading:

   ![DaedalusData Atlas Generation](docs/atlas-status.png)

4. Once complete, click **`EXPLORE DATASET`** to start exploring and labeling:

   ![DaedalusData Atlas Generated](docs/atlas-loaded.png)


### Configuration

The application is configured through the `compose.yaml` file. Key configuration options:

- Volume mounts for data directories
- Host ports: if 3000 or 8888 are taken on your machine, put `FRONTEND_PORT=3010` and/or `JUPYTER_PORT=8889` (or any free ports) in a `.env` file next to `compose.yaml`

## Data Organization

DaedalusData operates on the following data structures:

### Images

Place your image files in the `data/images/` directory, one 2D image per file (PNG is the tested format; the shipped notebooks also read JPEG). The image filenames (without extension) must match the keys in your metadata JSON file. Volumetric data (3D volumes, DICOM, NIfTI, stacks) is not supported and must be converted to 2D images before use.

Example structure:
```
data/images/
├── image1.png
├── image2.png
└── image3.png
```

### Metadata

Create a JSON file in the `data/metadata/` directory with image metadata. The structure should be a flat JSON object where keys are image names (without file extension) and values are objects containing atomic attributes.

Example `images.json`:
```json
{
  "image1": {
    "type": "sample",
    "size": 10.5,
    "category": "A"
  },
  "image2": {
    "type": "control",
    "size": 8.3,
    "category": "B"
  }
}
```

### Features

Features can be stored in two formats (You can store them however you like, but the sample dimred notebook would expect these formats):

1. **CSV format**:
   ```
   ,0,1,2,3
   image1,0.002,0.016,0.885,
   image2,0.055,0.844,,
   ```

2. **NPZ format**:
   ```python
   np.savez_compressed(
       "features.npz", 
       image_names=image_names,
       features=img_features_array
   )
   ```

The Jupyter notebooks provide templates for feature extraction.

### Projections

Projections are stored as JSON files in the `data/projections/` directory. A manifest file (`projection_manifest.json`) lists all available projections.

Example `projection_manifest.json`:
```json
[
  "umap_image_projection.json",
  "umap_combined_projection.json"
]
```

Example projection file:
```json
[
  {
    "image": "image1",
    "UMAP1": 1.3517,
    "UMAP2": -1.3488
  },
  {
    "image": "image2",
    "UMAP1": -1.4149,
    "UMAP2": 1.5770
  }
]
```

### Labels

Labels are organized into "alphabets" - sets of label categories. Each alphabet is stored as a JSON file with a unique ID.

Example label alphabet:
```json
{
  "id": "54f54ea2-a39b-4405-9e4c-9c5bd1456ea5",
  "name": "Category",
  "description": "Main image categories",
  "labels": [
    {
      "id": "843c0f3f-4403-4f30-babf-9f5863da86aa",
      "value": "Type A",
      "description": "Category A images",
      "color": "#17c200",
      "images": ["image1", "image3"]
    },
    {
      "id": "d43e75c8-91e7-4c2b-9302-feea559dc38b",
      "value": "Type B",
      "description": "Category B images",
      "color": "#de1753",
      "images": ["image2"]
    }
  ]
}
```

A manifest file (`label_manifest.json`) keeps track of all label alphabets:
```json
{
  "alphabets": [
    "alphabet_a52854a0-0a66-41b2-98e8-74d7da996caa.json",
    "alphabet_54f54ea2-a39b-4405-9e4c-9c5bd1456ea5.json"
  ]
}
```

## Usage Guide

### Workflow Overview

1. **Data Preparation**:
   - Place your images in `data/images/`
   - Create metadata in `data/metadata/images.json`

2. **Feature Extraction**:
   - Use the Jupyter notebooks to extract features from images
   - Save features to `data/features/`

3. **Dimensionality Reduction**:
   - Generate projections using the notebook templates
   - Save projections to `data/projections/`

4. **Exploration & Labeling**:
   - Use the frontend to explore your data
   - Create label alphabets and assign labels to images
   - Filter and analyze based on metadata attributes
   - Labeling in the frontend will update the label jsons in `data/labels/`

5. **Label-Informed Projections**:
   - After labeling, re-run `Dimensionality_Reduction.ipynb`
   - It writes one extra projection per label alphabet (`umap_labels_<alphabet>.json`), computed from the image features with that alphabet's labels appended
   - Reload the analysis page and pick the new projection in the projection selector
   - Repeat steps 4 and 5 as your labels change

### Jupyter Notebooks

The application provides template notebooks for:

1. **Data Loading**: Load and preprocess image data
2. **Feature Extraction**: Extract features from images using pre-trained models
3. **Dimensionality Reduction**: Project features to 2D space for visualization

The included notebooks implement standard, widely-used methods that work well out of the box:

#### Feature Extraction

The default feature extraction uses ResNet50, a pre-trained deep learning model:

```python
from tensorflow.keras.applications import ResNet50
from tensorflow.keras.applications.resnet50 import preprocess_input

# Pre-trained model for feature extraction
model = ResNet50(weights='imagenet', include_top=False, pooling='avg')

# Extract features from images
features = model.predict(preprocessed_images)
```

This approach provides robust image embeddings without requiring any machine learning expertise.

The same notebook turns the metadata into a table with a fixed column per attribute: numeric attributes are standardized, booleans become 0 or 1, and text attributes with at most 50 distinct values are one-hot encoded. Text attributes that are unique per image, such as names or IDs, are skipped.

#### Dimensionality Reduction

The standard dimensionality reduction uses UMAP to create 2D projections:

```python
def compute_normalized_umap(features, n_neighbors=15, min_dist=0.1, 
                           n_components=2, random_state=42):
    reducer = umap.UMAP(n_neighbors=n_neighbors, min_dist=min_dist, 
                       n_components=n_components, random_state=random_state)
    embedding = reducer.fit_transform(features)
    # Normalize coordinates such that the mean is 0 (centered)
    embedding_centered = embedding - np.mean(embedding, axis=0)
    return embedding_centered
```

The notebooks generate these projections:
- Image-only projection based on visual features
- Combined projection integrating image features and metadata, with the metadata scaled so that both count about equally
- One label-informed projection per label alphabet, once images have been labeled in the frontend

Access Jupyter at [http://localhost:8888](http://localhost:8888).

### Frontend Interface

The web interface provides tools for:

- Visualizing image collections in 2D projections
- Filtering and selecting images based on metadata
- Creating and managing label alphabets
- Visualizing metadata distributions with bar charts and violin plots
- Saving labels as plain JSON files in `data/labels/`, which other tools can read directly

Access the frontend at [http://localhost:3000](http://localhost:3000).

#### Controls on the Analysis Page

The analysis page shows the same list in a **Controls** card on top of the view. Close the card with its `x` and bring it back with the help button (`?`) in the top bar.

| Action | Effect |
| --- | --- |
| Left drag | Pan |
| Scroll | Zoom |
| Click an image | Lock the image and open its detail window |
| `Esc`, or click on empty space | Unlock the image |
| Right drag | Draw a lasso; the images inside replace the selection |
| `Ctrl` + right drag | Draw a lasso; the images inside are added to the selection |
| `Ctrl` + click an image | Add the image to the selection or remove it |

On macOS use `Cmd` instead of `Ctrl`.

#### Assigning Labels

1. Create a label alphabet with **Add Alphabet**, then add labels to it with **Add Label**.
2. Select images in the view with the lasso or with `Ctrl` + click.
3. Click a label in the Label Alphabet Manager. The switch above the labels has to be on **Assign to Label**.
4. Press **Assign N Images to "label"** below the labels. **Remove N Images from "label"** undoes an assignment.

A plain click on an image does not assign anything; it only opens the detail window. With the switch on **Select Images**, a click on a label adds all images of that label to the selection. A right click on a label highlights its images in the view, and a double click opens the label for editing.

## Testing

DaedalusData includes test suites for both the Python data processing and the frontend application.

### Python Tests

Validate data formats and structures:

```bash
# Run from project root
pytest

# Or inside Docker/Podman
docker compose exec app python -m pytest /app/tests
podman-compose exec app python -m pytest /app/tests
```

### Frontend Tests

Test the Nuxt.js API routes and components:

```bash
cd frontend
pnpm test        # Run tests
pnpm test:ci     # Run with coverage
```

See [tests/README.md](tests/README.md) for more details.

## Extending DaedalusData

### Adding Custom Feature Extractors

1. Create a new notebook in the `notebooks/` directory
2. Use the template notebooks as a guide
3. Save extracted features to `data/features/`

### Creating Custom Projections

1. Use the dimensionality reduction notebook as a template
2. Experiment with different algorithms (UMAP, t-SNE, PCA, etc.)
3. Save projections in the format described above
4. Update the projection manifest

## Contributing

Contributions are welcome! Please see our [Contributing Guidelines](CONTRIBUTING.md) for details on:

- Reporting bugs
- Suggesting features  
- Submitting pull requests
- Getting help and support

## License

This project is licensed under the GNU General Public License v3.0 - see the LICENSE file for details.

## Citation

If you use DaedalusData in your research, please cite:

```
@article{wyss2026daedalusdata,
  title={DaedalusData: A Dockerized Tool for Exploration, Knowledge Externalization and Labeling of Image Collections},
  author={Wyss, Alexander},
  journal={Journal of Open Source Software},
  year={2026},
  note={under review}
}
```

## Acknowledgments

This open-source implementation builds upon research originally published in IEEE Transactions on Visualization and Computer Graphics:

> A. Wyss, G. Morgenshtern, A. Hirsch-Hüsler and J. Bernard, "[DaedalusData: Exploration, Knowledge Externalization and Labeling of Particles in Medical Manufacturing — A Design Study](https://ieeexplore.ieee.org/document/10689477)" in IEEE Transactions on Visualization and Computer Graphics, vol. 31, no. 1, pp. 54-64, Jan. 2025, doi: 10.1109/TVCG.2024.3456329.

**Research Keywords**: Visual Analytics, Image Data, Knowledge Externalization, Data Labeling, Anomaly Detection, Medical Manufacturing

The original design study addressed quality control in medical manufacturing, specifically particle contamination in in-vitro diagnostics consumables, analyzed as 2D particle images. This dockerized implementation makes the DaedalusData approach available to researchers in other domains.

For more information about the design study methodology, evaluation results, and theoretical framework for knowledge externalization, please refer to the original publication.


# Appendix

### HPC deployment

```bash
# adjust the docker tag
singularity pull docker://ghcr.io/alexv710/daedalusdata/frontend:sha-a0a47b7
singularity run -B ./data:/app/data frontend_sha-5ed09d8.sif
```
