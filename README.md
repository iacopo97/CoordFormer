# CoordFormer: Give Me Any Coordinates and I Will Give You Labels

**WACV 2027**

Iacopo Curti, Pierluigi Zama Ramirez, Alioscia Petrelli, Luigi Di Stefano

[Project page](https://iacopo97.github.io/CoordFormer/index.html) · [arXiv](https://arxiv.org/abs/2609.08660)

![CoordFormer results on MaSS13K, DIS5K and KPIs](assets/teaser.jpg)

Segmentation results by CoordFormer on MaSS13K (left), DIS5K (center) and KPIs (right). CoordFormer predicts
labels directly at selected pixel locations, enabling highly detailed segmentation of very-high-resolution
images and capturing thin structures and fine boundaries.

## Code

- Training, evaluation and benchmark code: [iacopo97/CoordFormer-code](https://github.com/iacopo97/CoordFormer-code)
- Checkpoints: [iacopo97/CoordFormer on Hugging Face](https://huggingface.co/iacopo97/CoordFormer)

## Citation

```bibtex
@inproceedings{curti2027coordformer,
  title     = {CoordFormer: Give Me Any Coordinates and I Will Give You Labels},
  author    = {Curti, Iacopo and Zama Ramirez, Pierluigi and
               Petrelli, Alioscia and Di Stefano, Luigi},
  booktitle = {Proceedings of the IEEE/CVF Winter Conference on
               Applications of Computer Vision (WACV)},
  year      = {2027}
}
```

## Acknowledgements

This work was partially supported by DAIS – Ca' Foscari University of Venice within the IRIDE-B program.
We acknowledge ISCRA for awarding this project access to the LEONARDO supercomputer, owned by the EuroHPC Joint
Undertaking, hosted by CINECA (Italy). We also thank SINA for its support of this research.
