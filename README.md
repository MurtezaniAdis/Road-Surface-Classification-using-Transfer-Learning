# Road Surface Classification using Transfer Learning

A PyTorch project that compares pretrained and from-scratch convolutional neural networks for 27 road-surface classes.
The notebook evaluates a 200-image-per-class test subset and includes training, validation, metrics, and feature-visualization workflows.

## Results

Test subset: 27 classes, 200 images per class.

| Model | Test accuracy |
|---|---:|
| InceptionV3 (pretrained) | 70.1% |
| ResNet-18 (pretrained) | 68.3% |
| Deep CNN from scratch | 36.0% |
| Basic CNN from scratch | 30.8% |

Random guessing across 27 classes is about 3.7%.

## Approach

- PyTorch, with ResNet-18 and InceptionV3 pretrained on ImageNet
- Basic and deep CNN variants trained from scratch
- 1,000 training images sampled per class
- Resize, horizontal flip, rotation, color jitter, tensor conversion, and ImageNet normalization
- 10 training epochs

## My Contribution

**My contribution:** Data augmentation and analysis of the experimental results. I also worked with the transfer-learning models and implemented both CNN architectures trained from scratch.

Team: Güldogdu Melih, Mohammadi Maisam, Murtezani Adis.

## Dataset and Setup

Dataset: [RSCD Dataset on Kaggle](https://www.kaggle.com/datasets/cristvollerei/rscd-dataset-1million/data)

The notebook expects this structure in Google Drive:

```text
MyDrive/
└── Straßenerkennung/
    ├── data/
    │   ├── train/          # class-name subfolders
    │   ├── vali_20k/       # flat validation images
    │   └── test_50k/       # flat test images
    └── checkpoints/
```

## Run in Google Colab

1. Upload `notebook/colab_RSCD.ipynb` to Colab and select a GPU runtime.
2. Download the Kaggle dataset and place `train`, `vali_20k`, and `test_50k` under `MyDrive/Straßenerkennung/data/`.
3. Run the notebook. It mounts Google Drive and uses the folder paths above.

Colab dependencies used by the notebook:

```python
!pip install tqdm matplotlib pillow timm -q
```

PyTorch, torchvision, NumPy, scikit-learn, and seaborn are imported by the notebook; Colab provides or supports them through its standard environment.

## Report

- [Project report](docs/Report.pdf)
