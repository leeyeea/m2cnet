# M2CNet: Mixture\-of\-Experts Guided Multi\-Scale Feature Aggregation with Cross\-Scale Interaction for UAV Object Detection

**Official PyTorch implementation of M2CNet**

\&lt;\!\-\- Badges \-\-\&gt;



## 📌 Introduction

Unmanned Aerial Vehicle \(UAV\) tiny object detection faces critical challenges including extreme scale variation, sparse object features, complex background interference, and insufficient cross\-scale feature correlation, which severely limit detection accuracy and robustness\. To address these issues, we propose a novel end\-to\-end detection framework named **M2CNet**\.

M2CNet designs a mixture\-of\-experts guided multi\-scale feature aggregation mechanism combined with a delicate cross\-scale interaction module\. It adaptively activates expert branches for different\-scale aerial features, fully mines complementary information between multi\-level feature maps, strengthens feature representation capability of tiny UAV objects, and effectively suppresses background noise\. Extensive experiments on mainstream UAV detection datasets demonstrate that our method achieves superior performance compared with state\-of\-the\-art tiny object detection algorithms\.

## 🚧 Code Release Notice

**The full source code, pre\-trained weights, training logs and test scripts of M2CNet will be publicly available immediately after the corresponding paper is officially published\.**

Please star and watch this repository to get the latest update notifications\. We will complete code sorting, documentation optimization and open\-source release as soon as the paper is accepted and published\.

## ✨ Core Innovations

- **Mixture\-of\-Experts Guided Feature Aggregation**: Proposes a lightweight expert branch selection mechanism, which adaptively matches optimal feature extraction experts for tiny, small and medium UAV objects, solving the problem of single feature extraction paradigm failing to adapt to diverse aerial object scales\.

- **Cross\-Scale Interaction Module**: Builds bidirectional information propagation paths between multi\-scale features, realizes mutual compensation of shallow detail features and deep semantic features, significantly improving the feature discrimination of tiny objects in complex aerial scenes\.

- **High Efficiency \&amp; Practicability**: The proposed module is plug\-and\-play, which can be seamlessly integrated into mainstream one\-stage and two\-stage detection frameworks with negligible computational overhead, suitable for real\-time UAV aerial detection tasks\.

## 🛠️ Environment Requirements

The code will be developed and tested under the following environment configurations \(subsequent updates will be synchronized with the official code\):

- Python \&gt;= 3\.11

- PyTorch \&gt;= 2\.8, Torchvision \&gt;= 0\.11

- CUDA \&gt;= 13\.1

- OpenCV\-Python

- NumPy, Pillow, Matplotlib, Tqdm

We will provide a complete `requirements\.txt` configuration file after code open\-source for one\-click environment deployment\.

## 📂 Repository Structure \(Pending Update\)

The final repository structure will follow standard academic project specifications, and the complete directory will be updated with code release:

```Plain Text
M2CNet/
├── configs/         # Model training and test configuration files
├── datasets/        # UAV dataset processing scripts
├── models/          # Core M2CNet network modules
├── utils/           # Tool functions, metrics and log scripts
├── weights/         # Pre-trained model weights
├── train.py         # Model training script
├── test.py          # Model evaluation script
├── demo.py          # Inference demo script
└── requirements.txt # Environment dependency configuration

```

## 📊 Experimental Results \(Pending Update\)

Quantitative and qualitative experimental results on mainstream UAV tiny object detection datasets \(including **VisDrone, UAVDT**\) will be updated after the paper is published, including comparison with SOTA methods, ablation experiments and visualization results\.



## 📧 Contact

For academic cooperation, code usage questions or bugs feedback, please contact the author or submit Issues in this repository\. We will reply and resolve relevant questions in a timely manner\.

## 📄 License

This project is open source under the **Apache 2\.0 License**\. All codes and weights are only for academic research, commercial use is prohibited without authorization\.
