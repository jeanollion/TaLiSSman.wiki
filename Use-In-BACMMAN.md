# Use TaLiSSman in BACMMAN

## Install bacmman with tensorflow 2 wrapper
- Follow instructions in [this page](https://github.com/jeanollion/bacmman/wiki/Installation) to install BACMMAN.
- In the Deep Learning section, follow the instructions for Tensorflow 2.x with CPU support (GPU is for advanced users)
- Start BACMMAN from the menu `Plugins` > `BACMMAN` > `BACteria in Mother Machine ANalyzer`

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
  - Download and unzip the weights into a folder named `DLModels` located in the `Working Directory` previously set.
  - Close the `DL Model Library`

## Import data and run
- [Download the example dataset](https://drive.google.com/uc?export=download&id=1FQ8Ksvjzhl_vHjdVg2_ze-AHoAIsIkt0) and unzip the example dataset.
- Import images using the command `Run` > `Import/re-link Images` and select the folder containing the images. The 4 imported positions will be displayed in the `Position` panel of the `Home` tab.
- Run _Pre-Processing_ and _Segmentation_: in the `Home` tab, select `Pre-Processing` and `Segmentation and Tracking` in the `Tasks` panel, and use the command `Run` > `Run Selected Tasks`

_Notes:_
- If the image format differs, refer to the [documentation](https://github.com/jeanollion/bacmman/wiki/Image-Import) to configure the import method.
- The configuration template includes a pre-processing step that selects a 5 slices with a 0.2µm step. It should be configured according to your data.

## Display Results
From the `Data Browsing` tab:
- Right-click on a position, select Open `Kymograph` > `BacteriaTL_5s2`.
- The position will be displayed and segmented objects can be selected interactively.
- Press `ctrl + A` to display all segmented objects.

_Notes:_
- Shortcut list is available with `F1` key
- Shortcut for QWERTY keyboard layout can be set from the menu `Help` > `Shortcut Preset` 

## Adjust Configuration
From the `Configuration Test` tab:
- Select the `Processing` step
- Select a position
- Parameters are displayed in the `Configuration` panel. Unfold : `Processing Pipeline` > `Segmentation algorithm`.
- Description of parameters is displayed as popup on hover
- The main parameter to adjust is `Split Threshold`, that will affect the degree of over/under-segmentation.
- To test the current configuration: right-click on `Segmentation algorithm` choose `Test Segmenter`. Input, output and intermediate images will be displayed. In this case the predicted _Euclidean Distance Map_ is displayed.
- To save the modifications: from the menu `Dataset` select `Save Configuration Changes`.
