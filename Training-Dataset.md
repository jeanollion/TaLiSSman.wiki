# Generate a training dataset with BACMMAN

## Input data
### Transmitted Light Stack
For prediction we recommend stacks of 5 slices with a 0.2µm step, in range [-0.6µm, -1.4µm] (relatively to the focal plane), however for the training procedure we advise to acquire stacks of about 25 slices with a 0.1µm step in the range [-0.1µm, -2µm].
This will allow to improve robustness to loss of focus and to defects in flatness of the agar-pad thanks to a data augmentation step that selects randomly 5 slices with a 0.2µm within the 25 slices.

### Labels
TaLiSSman network is trained in a supervised way, which means labelled images<sup name="a1">[1](#f1)</sup> are required.
We recommend to use a constitutive cytoplasmic fluorescent marker, that can be segmented using rule-driven algorithm (e.g. as in bacmman's [example dataset2](https://github.com/jeanollion/bacmman/wiki/Example-Datasets) configuration) and [manually curated](https://github.com/jeanollion/bacmman/wiki/Data-Curation).


## Input data
### Transmitted Light Stack
For prediction we recommend stacks of 5 slices with a 0.2µm step, in range [-0.6µm, -1.4µm] (relatively to the focal plane), however for the training procedure we advise to acquire stacks of about 25 slices with a 0.1µm step in the range [-0.1µm, -2µm].
This will allow to improve robustness to loss of focus and to defects in flatness of the agar-pad thanks to a data augmentation step that selects randomly 5 slices with a 0.2µm within the 25 slices.

### Labels
We recommend to use a constitutive cytoplasmic fluorescent marker, that can be segmented using rule-driven algorithm (e.g. as in bacmman's [example dataset2](https://github.com/jeanollion/bacmman/wiki/Example-Datasets) configuration) and [manually curated](https://github.com/jeanollion/bacmman/wiki/Data-Curation).


## Input data
### Transmitted Light Stack
For prediction we recommend stacks of 5 slices with a 0.2µm step, in range [-0.6µm, -1.4µm] (relatively to the focal plane), however for the training procedure we advise to acquire stacks of about 25 slices with a 0.1µm step in the range [-0.1µm, -2µm].
This will allow to improve robustness to loss of focus and to defects in flatness of the agar-pad thanks to a data augmentation step that selects randomly 5 slices with a 0.2µm within the 25 slices.

### Labels
We recommend to use a constitutive cytoplasmic fluorescent marker, that can be segmented using rule-driven algorithm (e.g. as in bacmman's [example dataset2](https://github.com/jeanollion/bacmman/wiki/Example-Datasets) configuration) and [manually curated](https://github.com/jeanollion/bacmman/wiki/Data-Curation).


## Input data
### Transmitted Light Stack
For prediction we recommend stacks of 5 slices with a 0.2µm step, in range [-0.6µm, -1.4µm] (relatively to the focal plane), however for the training procedure we advise to acquire stacks of about 25 slices with a 0.1µm step in the range [-0.1µm, -2µm].
This will allow to improve robustness to loss of focus and to defects in flatness of the agar-pad thanks to a data augmentation step that selects randomly 5 slices with a 0.2µm within the 25 slices.

### Labels
We recommend to use a constitutive cytoplasmic fluorescent marker, that can be segmented using rule-driven algorithm (e.g. as in bacmman's [example dataset2](https://github.com/jeanollion/bacmman/wiki/Example-Datasets) configuration) and [manually curated](https://github.com/jeanollion/bacmman/wiki/Data-Curation).


## Input data
### Transmitted Light Stack
For prediction we recommend stacks of 5 slices with a 0.2µm step, in range [-0.6µm, -1.4µm] (relatively to the focal plane), however for the training procedure we advise to acquire stacks of about 25 slices with a 0.1µm step in the range [-0.1µm, -2µm].
This will allow to improve robustness to loss of focus and to defects in flatness of the agar-pad thanks to a data augmentation step that selects randomly 5 slices with a 0.2µm within the 25 slices.

### Labels

We recommend to use a constitutive cytoplasmic fluorescent marker, that can be segmented using rule-driven algorithm (e.g. as in bacmman's [example dataset2](https://github.com/jeanollion/bacmman/wiki/Example-Datasets) configuration) and [manually curated](https://github.com/jeanollion/bacmman/wiki/Data-Curation).

---
[<b name="f1">1</b>](#a1) Images with one distinct integer value per bacteria.
