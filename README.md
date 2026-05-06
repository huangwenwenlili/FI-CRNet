# DVPNet: FI-CRNet: Frequency Interaction for Cloud Removal in Remote Sensing Images

Pengchen Lei, Xiaomeng Xin, Xuena Qiu, Wenli Huang, Yang Wu, and Ye Deng, "FI-CRNet: Frequency Interaction for Cloud Removal in Remote Sensing Images", 2026

<!-- <!-- #### 🔥🔥🔥 News -->

- **2025-08-25:** Readme and config are released. 🎊🎊🎊 
- pending 1:** DVPNet Network. 🎊🎊🎊 
- pending 2:** pretrain-models. 🎊🎊🎊 

---

> **Abstract:** Remote sensing imagery is often degraded by cloud cover, causing severe information loss and hindering downstream Earth observation tasks. Although recent deep learning methods, including CNN- and Transformer-based models, have achieved promising progress in cloud removal, they mainly operate in the spatial domain and largely overlook the frequency-domain discrepancies introduced by clouds of different types and densities. This limitation restricts their ability to generalize across diverse cloud corruption scenarios. To address this issue, we propose a Frequency Interaction Cloud Removal Network (FI-CRNet), which introduces a novel Frequency-Aware Modulation (FAM) mechanism for high-fidelity cloud-free image reconstruction. The FAM module consists of two components. First, the Frequency Decomposition (FD) module explicitly separates input features into low-frequency cloud-affected components and high-frequency detail-rich components through spectral analysis, while aligning them with decoder features via cross-attention. Second, the Cross-Frequency Interaction (CFI) module adaptively integrates these components through a dual-gate weighting mechanism, including spatial and channel gates, to suppress cloud interference while enhancing structural and textural details.
By jointly modeling frequency-domain cues and spatial features, FI-CRNet enables robust and adaptive reconstruction under diverse cloud conditions. Extensive experiments show that our method outperforms state-of-the-art techniques across diverse cloud scenarios. The source code and pre-trained models will be publicly available at: \url{https://github.com/huangwenwenlili/FI-CRNet}.

![](figs/network-architecture.jpg)


---



## ⚙️ Installation

- Python 3.9.0

- PyTorch 1.13.1

- NVIDIA GPU + [CUDA](https://developer.nvidia.com/cuda-downloads) 11.7

- Clone this repo:

  ```bash
  git clone https://github.com/huangwenwenlili/FI-CRNet.git
  cd FI-CRNet
  ```

- Create conda environment:

  ```bash
  conda env create -f FI-CRNet-env.yml -n FICR
  conda activate FICR 
  ```



## 🔗 Contents

1. [Datasets](#datasets)
1. [Models](#models)
1. [Training](#training)
1. [Testing](#testing)
1. [Results](#results)
1. [Citation](#citation)
1. [Acknowledgements](#acknowledgements)

---



## <a name="datasets"></a>🖨️ Datasets
- ```RICE-I```: It consists of 500 pairs of filmy and cloud-free images obtained from Google Earth. 
[RICE-I](https://github.com/BUPTLdy/RICE_DATASET)
- ```RICE-II```: It consists of 736 pairs of images captured by Landsat 8 OLI/TIRS, including cloudy, cloudless, and mask images. The mask images were created using the Landsat Level-1 quality band to identify regions affected by clouds, cloud shadows, and cirrus clouds. The cloudless images were captured at the same location as the corresponding cloud images with a maximum interval of 15 days. [RICE-II](https://github.com/BUPTLdy/RICE_DATASET)
- ```T-CLOUD```: The T-CLOUD, a real scene thin cloud dataset captured from Landsat 8 RGB images, contains 2,939 image pairs. The cloudy images and their clear counterparts are separated by one satellite re-entry period (16 days). These images are carefully selected with similar lighting conditions and are cropped into $256 \times 256$ patches. The dataset is split into 2351 images for training and 588 for testing. 
[T-CLOUD](https://github.com/haidong-Ding/Cloud-Removal)


Download training and testing datasets and put them into the corresponding folders of `./datasets/`.



## <a name="models"></a>📦 Models

[Rice1 pretrained model Baidu Disk](https://pan.baidu.com/s/XXX)

[Rice2 pretrained  model Baidu Disk](https://pan.baidu.com/s/XXX)

[T-CLOUD pretrained model Baidu Disk](https://pan.baidu.com/s/XXX)


## <a name="training"></a>🔧 Training
- The training configuration is in folder `option/RICE1-CR.yml`,  `option/RICE2-CR.yml`, and `option/T-CLOUD-CR.yml`.

    - The argument `dataroot_gt` in the `.yml` file specifies the path to the training dataset.
    - The argument `name` in the `.yml` file specifies the path to the training model (*.pth). By default, it is set to the `./experiments/name` folder.
    - The training experiments are stored in the `./experiments` directory.

- Run the following scripts for training
  ```shell
  # RICE1, input=256*256, 1 A100 GPU
  sh train_script/rice1.sh
  
  # RICE2, input=256*256, 1 A100 GPU
  sh train_script/rice2.sh

  # T-CLOUD, input=256*256, 1 A100 GPU
  sh train_script/t_cloud.sh
  ```
  ```
   - Set `-opt` as the model configuration option in the '.sh' command.
  ```

## <a name="testing"></a>🔨 Testing
- Download the pre-trained [models](https://pan.baidu.com/s/XXX) and place them in `./experiments` directory.

- Use RICE1, RICE2, and T-CLOUD testing datasets.

- Test the model. 
Run the following scripts for training
  ```shell
  # RICE1
  sh test_script/rice1_test.sh

  # RICE2
  sh test_script/rice2_test.sh

  # T-CLOUD
  sh test_script/t_cloud_test.sh
  ```
  ```
  - Set `--opt` as the model configuration option.
  - Set `--input_dir` as the input test dataset path.
  - Set `--input_truth_dir` as the input test dataset ground truth path.
  - Set `--result_dir` as output image path.
  - Set `--weights` as the pretrained-model path.
  - The default results will be saved under the *output* folder.
  ```

## <a name="results"></a>🔎 Results

We achieved state-of-the-art performance. Detailed results can be found in the paper.

<details>
<summary>Quantitative Comparison (click to expand)</summary>

- Quantitative comparison results on the four datasets in Table I of the main paper. Metrics marked with ↓ are better when lower, and those with ↑ are better when higher. Best results are shown in bold.

<p align="center">
  <img width="900" src="figs/results.png">
</p>
</details>

<details>
<summary>Visual Comparison (click to expand)</summary>

- RICE2 results in Figure 1 of the main paper

<p align="center">
  <img width="900" src="figs/performance-rice2.jpg">
</p>



</details>



## <a name="citation"></a>📎 Citation

If you find the code helpful in your research or work, please cite the following paper(s).

```
@ARTICLE{wu2024cr,
	author={Pengchen Lei, Xiaomeng Xin, Xuena Qiu, Wenli Huang, Yang Wu, and Ye Deng},
	journal={XXX}, 
	title={FI-CRNet: Frequency Interaction for Cloud Removal in Remote Sensing Images}, 
	year={2026}}
```


## License
<br />
The codes and the pre-trained models in this repository are under the MIT license as specified by the LICENSE file.
This code is for educational and academic research purpose only.

## <a name="acknowledgements"></a>💡 Acknowledgements

This code is built on [Restormer](https://github.com/swz30/Restormer). We thank the authors for sharing their codes.
