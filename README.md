# VCR-Synthetic

This repository contains the code and dataset information associated with the experiments reported in our V3SC @ ICPR paper:
* _Revisiting Vehicle Color Recognition in Long-Tailed Surveillance Scenarios_ [[arXiv]](https://arxiv.org/abs/2606.13625)

The project investigates synthetic data generation for Vehicle Color Recognition (VCR) under long-tailed and surveillance-like conditions. This repository includes the experimental code used for training and evaluation, as well as instructions for requesting access to the datasets.

# Code

The source code will be made available soon.

# Dataset

The released dataset is a two-part curated synthetic dataset for vehicle color recognition:

VCR-T2I-Synthetic, generated with RunDiffusion/Juggernaut-XL using text-to-image prompts.
VCR-I2I-Synthetic, generated with Gemini 2.0 Flash using image-conditioned generation based on vehicle images from UFPR-VeSV.

The dataset construction protocol, curation process, and initial experimental results are described in our paper.

## VCR-T2I-Synthetic

VCR-T2I-Synthetic contains 12,951 synthetic vehicle images generated through a text-to-image pipeline using RunDiffusion/Juggernaut-XL.

This subset was designed to increase the availability of samples for vehicle color recognition, especially for underrepresented color categories. However, images do not necessarily reproduce the visual of real-world vehicles and scenarios.

## VCR-I2I-Synthetic

VCR-I2I-Synthetic was generated with an image-to-image strategy using Gemini 2.0 Flash. The generation process was conditioned on images from the [UFPR-VeSV](https://github.com/Lima001/UFPR-VeSV-Dataset) dataset, which was kindly made available by its authors.

Unlike purely text-generated images, VCR-I2I-Synthetic was designed to preserve characteristics of real surveillance scenarios, including vehicle viewpoint, occlusion and visuals.

The UFPR-VeSV dataset contains vehicle images collected under diverse capture conditions, including frontal and rear views, daytime and nighttime acquisition, and infrared imagery. Since VCR-I2I-Synthetic is derived from UFPR-VeSV images, access to this subset follows the same academic and non-commercial restrictions required by the original dataset.

# How to Obtain the Dataset

Licensing under construction.

# Citation 

If you use our code or datasets in your research, please cite our paper:

* V. Orrú, B. H. Foggiatto, G. E. Lima, D. Menotti, R. Laroca, “Revisiting Vehicle Color Recognition in Long-Tailed Surveillance Scenarios” in *International Conference on Pattern Recognition (ICPR) – V3SC Workshop*, pp. 1-15, Aug 2026. [[arXiv]](https://arxiv.org/abs/2606.13625)

```bibtex
@inproceedings{orru2026revisiting,
  title = {Revisiting Vehicle Color Recognition in Long-Tailed Surveillance Scenarios},
  author = {V. {Orrú} and B. {Foggiatto} and G. E. {Lima} and D. {Menotti} and R. {Laroca}},
  year = {2026},
  month = {Aug},
  booktitle = {International Conference on Pattern Recognition (ICPR) -- V3SC Workshop},
  pages = {1-15},
  doi = {},
  issn = {}
}
```

## Related publications

A list of all our papers on vehicle identification can be seen [here](https://scholar.google.com/scholar?hl=pt-BR&as_sdt=0%2C5&as_ylo=2018&q=allintitle%3A+plate+OR+license+OR+vehicle+author%3A%22Rayson+Laroca%22&btnG=).
