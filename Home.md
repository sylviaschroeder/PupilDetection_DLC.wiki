This page will explain in more detail how to use this repo in order to detect the pupil in your videos.
# Expected video input and output of network
Your videos should consist of close up images of a mouse's eye like in the image below. I expect that detection will not work well for other views, e.g. videos including the snout.

The network is trained to detect 4 edge of the pupil (top, bottom, left, right) and approximately the centers of the top and bottom eye lids. The image below is one example showing these 6 points as marked by me for training (dots) and as predicted from the network (+).

![](https://github.com/sylviaschroeder/PupilDetection_DLC/blob/master/DLC%20data/Pupil-Sylvia-2020-04-27/evaluation-results/iteration-0/PupilApr27-trainset95shuffle1/LabeledImages_DLC_resnet50_PupilApr27shuffle1_1030000_snapshot-1030000/Test-2015-09-26_1_SS048_eye-img10014.png?raw=true)

# Prerequisites
Install [DeepLabCut (DLC)](https://github.com/DeepLabCut/DeepLabCut) as explained [here](https://github.com/DeepLabCut/DeepLabCut) if you haven't done so before. If you run into problems the [Forum](https://forum.image.sc/tag/deeplabcut) is a good place to get answers and find solutions.

# Steps to run trained network on your videos
## 1. Adjust configuration file
Open `\DLC data\Pupil-Sylvia-2020-04-27\config.yaml` in a text editor. Change the following:

* project path: the path to `config.yaml`

## 2. Run DLC to label videos
The following steps are substeps of the DLC pipeline described in detail [here](https://github.com/DeepLabCut/DeepLabCut/blob/master/docs/UseOverviewGuide.md#option-3-using-the-program-terminal-start-ipython). There are different ways how you can run this code. Here I describe my way (as Windows user).

1. Open Command Prompt (run as administrator).
2. `activate DLC-GPU` (if you have installed the version of DLC that uses GPUs, otherwise change this statement accordingly)
3. (optional) `pip install --upgrade deeplabcut`
4. `ipython`
5. `import deeplabcut`
6. `config_path = r'_path to config.yaml_'` (the `r` is only necessary for Windows)
7. `videos = [_list of paths to the videos you want to analyse_]`
8. `deeplabcut.analyze_videos(config_path, videos, save_as_csv = True)` (the last argument saves the results also as a .csv file, which can be easily read by many softwares, e.g. Matlab; 
