<div align="center">

# GaussianMVD

### End-to-End Implicit 3D Gaussian Modeling with Probabilistic Decoding for Multi-View Pedestrian Detection

**ACM Multimedia 2026**

[Yunhao Deng](mailto:23115072@bjtu.edu.cn)<sup>1</sup> ·
[Jing Sun](mailto:jing.sun1@siat.ac.cn)<sup>2,†</sup> ·
[Honghui Li](mailto:hhli@bjtu.edu.cn)<sup>1,†</sup> ·
[Xiaoyu Li](mailto:lixiaoyu_83@163.com)<sup>3</sup> ·
[Yifei Xu](mailto:belonxu_1@xjtu.edu.cn)<sup>4</sup> ·
[Fan Zhang](mailto:zhangfan@siat.ac.cn)<sup>2</sup> ·
[Jianping Fan](mailto:jp.fan@siat.ac.cn)<sup>2</sup>

<sup>1</sup>Beijing Jiaotong University &nbsp;·&nbsp;
<sup>2</sup>Shenzhen Institutes of Advanced Technology, CAS &nbsp;·&nbsp;
<sup>3</sup>China Academy of Railway Sciences &nbsp;·&nbsp;
<sup>4</sup>Xi'an Jiaotong University

<sub><sup>†</sup>Corresponding authors</sub>

[![Paper](https://img.shields.io/badge/Paper-ACM%20DL-B31B1B.svg)](https://doi.org/10.1145/3767308.3835140)
[![Supplementary](https://img.shields.io/badge/Supplementary-PDF-2E7D32.svg)](supplementary/GaussianMVD-MM26-Supplementary.pdf)
[![Code](https://img.shields.io/badge/Code-coming%20soon-orange.svg)](#code)
[![License](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](LICENSE)

<img src="assets/fig1-intuition.jpg" width="85%" alt="Voxel grids vs. adaptive 3D Gaussians">

</div>

---

The first end-to-end implicit 3D Gaussian framework for multi-view pedestrian detection. It learns adaptive 3D
Gaussians directly from multi-view images under BEV supervision alone — no external detectors, no depth models, no
multi-stage optimization — and decodes sub-pixel coordinates by taking the expectation of the rendered posterior
instead of its discrete peak. State of the art among methods without extra supervision on WildTrack and MultiviewX.

<details>
<summary><b>Abstract</b></summary>

<br>

Multi-view pedestrian detection (MVD) mitigates occlusion and missed detections in single-view settings by
aggregating multi-camera observations into a unified bird's-eye-view (BEV) representation. Recent advances
construct 3D scene representations by lifting 2D image features into 3D space. However, these methods typically
rely on fixed-size voxel grids as the final scene representation, resulting in spatially discrete and rigid
modeling that limits fine-grained localization and scale-adaptive representation of pedestrians at different
scales. In this paper, we propose GaussianMVD, the first end-to-end trainable implicit 3D Gaussian framework for
multi-view pedestrian detection. Our method directly learns a detection-oriented implicit 3D Gaussian
representation from multi-view images using only BEV supervision, without relying on any external models or
multi-stage optimization. This formulation enables fine-grained and scale-adaptive modeling of pedestrians through
learnable 3D Gaussians. To eliminate alignment errors introduced by directly mapping 2D pixels to 3D Gaussians, we
design a 3D Gaussian predictor based on voxel alignment, which elevates the dimensionality of feature associations
from 2D images to a unified 3D space, thus avoiding matching errors from the source. Furthermore, 3D Gaussian
rasterization renders the BEV as a continuous 2D probability distribution, yet traditional MVD decoding methods
only sample peak pixels from discrete BEV grids, failing to effectively leverage gradient information in the
Gaussian distribution neighborhood. Therefore, we propose a posterior probability distribution decoding method that
computes the expectation of the pedestrian probability distribution to achieve more precise localization
coordinates. Experiments on WildTrack and MultiviewX demonstrate that GaussianMVD achieves state-of-the-art
performance among methods without extra supervision.

</details>

## News

- **2026-08** — Supplementary material released.
- **2026-07** — Paper accepted to ACM Multimedia 2026. 🎉

## Supplementary Material

📄 **[GaussianMVD-MM26-Supplementary.pdf](supplementary/GaussianMVD-MM26-Supplementary.pdf)**

| Sec. | Contents |
|---|---|
| 1 | Detailed analysis of evaluation metrics — QMOD's derivation, properties and proofs |
| 2 | Training dynamics analysis |
| 3 | Generalizability of 3D Gaussian rendering |
| 4 | Generalizability of posterior probability distribution decoding |
| 5 | Full pipeline efficiency |

## Code

🚧 **Coming soon.** The implementation, configs and pretrained weights will be released here after publication.
Watch this repository to be notified.

## Citation

```bibtex
@inproceedings{deng2026gaussianmvd,
  author    = {Deng, Yunhao and Sun, Jing and Li, Honghui and Li, Xiaoyu and
               Xu, Yifei and Zhang, Fan and Fan, Jianping},
  title     = {GaussianMVD: End-to-End Implicit 3D Gaussian Modeling with
               Probabilistic Decoding for Multi-View Pedestrian Detection},
  booktitle = {Proceedings of the 34th ACM International Conference on Multimedia
               (MM '26)},
  year      = {2026},
  location  = {Rio de Janeiro, Brazil},
  publisher = {Association for Computing Machinery},
  address   = {New York, NY, USA},
  isbn      = {979-8-4007-2213-4},
  doi       = {10.1145/3767308.3835140}
}
```

## Acknowledgements

Supported by the National Key Research and Development Project under Grant 2023YFC3321600.

Built on the work of [3D Gaussian Splatting](https://github.com/graphdeco-inria/gaussian-splatting),
[MVDet](https://github.com/hou-yz/MVDet), [MVDeTr](https://github.com/hou-yz/MVDeTr),
[EarlyBird](https://github.com/tteepe/EarlyBird) and [TrackTacular](https://github.com/tteepe/TrackTacular) —
thanks to their authors for releasing code and datasets.

## License

The supplementary material and figures in this repository are released under [CC BY 4.0](LICENSE), matching the
paper's open-access licence. The code will carry its own licence when released.
