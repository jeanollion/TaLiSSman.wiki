# Use TaLiSSman in BACMMAN

## Install bacmman with tensorflow 2 wrapper
- Follow instructions in [this page](https://github.com/jeanollion/bacmman/wiki/Installation) to install BACMMAN.
- In the Deep Learning section, follow the instructions for Tensorflow 2.x (either CPU or GPU depending on your hardware)

## Configuration

- If not already done, from the `Home` tab: right-click on `Working Directory` and choose a folder that will contain the data.
- Create a new _dataset_ using the provided configuration template:
 - From the menu `Dataset` select `New dataset from Github`
 - In the github credentials enter `jeanollion` as username and press `enter`
 - Choose the configuration: `TaLiSSman` > `prediction`
 - Click `Ok`.
- Download the trained model weights:
 - From the `Import` menu choose `DL Model Library`
 - Enter the `jeanollion` in the first area of the github credentials and click on `Connect`
 - Unfold `TaLiSSman` > `bact_TL`, double click on the link. If a web browser does not open automatically, the link will be copied to the clipboard, paste it into a web browser.
 - Download and unzip the weights to a folder named `DLModels` located in the `Working Directory` previously set.

## Import data and run
- [Download the example dataset](https://drive.google.com/uc?export=download&id=1FQ8Ksvjzhl_vHjdVg2_ze-AHoAIsIkt0) and unzip the example dataset.
- Import images using the command `Run` > `Import/re-link Images` and select the folder containing the images. The 4 imported positions will be displayed in the `Position` panel of the `Home` tab.
- Run _Pre-Processing_ and _Segmentation_: in the `Home` panel, select those actions in the `Tasks` panel, and use the command `Run` > `Run Selected Tasks`

_Notes:_
- If the image format differs, refer to the [documentation](https://github.com/jeanollion/bacmman/wiki/Image-Import) to configure the import method.
- The configuration template includes a pre-processing step that selects a 5 slices with a 0.2µm step. It should be configured according to your data.
