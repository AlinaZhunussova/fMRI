# LayNii tSNR comparison

A notebook comparing two fMRI sequences at equal scan time. It uses LayNii `LN_SKEW` for voxelwise quality maps and calculates tSNR in regions of interest.

Open `laynii_tsnr_qa.ipynb` to see the explanation and code. To run it, change `base` and `laynii` to your own folders. The data is not included.

**Requirements:** [LayNii](https://github.com/layerfMRI/LAYNII) and `pip install nibabel nilearn numpy scipy pandas matplotlib`

**Reference:** Huber et al. (2021), LayNii: A software suite for layer-fMRI, NeuroImage 237, 118091.
