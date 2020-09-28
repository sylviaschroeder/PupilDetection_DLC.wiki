This page will explain in more detail how to use this repo in order to detect the pupil in your videos.
# Expected video input and output of network
Your videos should consist of close up images of a mouse's eye like in the image below. I expect that detection will not work well for other views, e.g. videos including the snout.

The network is trained to detect 4 edge of the pupil (top, bottom, left, right) and approximately the centers of the top and bottom eye lids. The image below is one example showing these 6 points as marked by me for training (dots) and as predicted from the network (+).

![](https://github.com/sylviaschroeder/PupilDetection_DLC/blob/master/DLC%20data/Pupil-Sylvia-2020-04-27/evaluation-results/iteration-0/PupilApr27-trainset95shuffle1/LabeledImages_DLC_resnet50_PupilApr27shuffle1_1030000_snapshot-1030000/Test-2015-09-26_1_SS048_eye-img10014.png?raw=true)

# Prerequisites
Install [DeepLabCut (DLC)](https://github.com/DeepLabCut/DeepLabCut) as explained [here](https://github.com/DeepLabCut/DeepLabCut) if you haven't done so before. If you run into problems the [Forum](https://forum.image.sc/tag/deeplabcut) is a good place to get answers and find solutions. A useful way to find out about specific uses of DLC functions, type `deeplabcut._function name_?`. For this to work you first need to perform steps 1-5 from [2. Run DLC to label videos](https://github.com/sylviaschroeder/PupilDetection_DLC/wiki#2-run-dlc-to-label-videos).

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
8. `deeplabcut.analyze_videos(config_path, videos, save_as_csv = True)` (the last argument saves the results also as a .csv file, which can be easily read by many softwares, e.g. Matlab; otherwise only an .h5 file is saved)
9. (optional) `deeplabcut.filterpredictions(config_path, videos)` (this smooths the trajectories of the detected markers; look up the function for details)

## 2b. Another way to label videos using google Colab

0. You need to have installed CUDA, GPU driver, Python 3. Instructions can be found [here](https://github.com/DeepLabCut/DeepLabCut/blob/master/docs/installation.md) <br/>
1. Open [google colab notebook](https://colab.research.google.com/notebooks/intro.ipynb) <br/>
2. Type the following in order to load deeplabcut and provide settings: <br/>
`!pip install deeplabcut` <br/>
`%tensorflow_version 1.x` <br/>
`import os` <br/>
`os.environ["DLClight"]="True"` <br/>
`import deeplabcut` <br/>
3. Mount google drive to give the notebook access to it. You should put the videos you want to analyse and the trained network into the google drive. <br/>
`from google.colab import drive` <br/>
`drive.mount('/content/drive/')` <br/>
`%cd '/content/drive/My Drive/'` <br/>
4. Provide the paths to the trained network and the videos you wish to annotate. Then run video analysis. <br/>
`videofile_path= [r'/_path_to_your_video_']` # Enter the paths of your videos OR FOLDER you want to grab frames from. <br/>
`path_config_file= r'/_path_to_your_config_'` <br/>
`deeplabcut.analyze_videos(path_config_file,videofile_path, save_as_csv=True)` <br/>
5. To create labelled videos: <br/>
`deeplabcut.create_labeled_video(path_config_file,videofile_path)` <br/>

## 2c. Graphic interface to label videos.
Start Anaconda, run: <br/>
`activate DLC-GPU` <br/>
`ipython` <br/>
`import deeplabcut` <br/>
`deeplabcut.launch_dlc()` <br/>

## 3. Check the labels (optional but recommended)
The steps here continue from the previous paragraph.

10. `deeplabcut.plot_trajectories(config_path, videos, showfigures=True)` and/or `deeplabcut.plot_trajectories(config_path, videos,  showfigures=True, filtered=True)`
11. `deeplabcut.create_labeled_video(config_path, videos, save_frames=True, filtered=True)` (delete last input argument if trajectories not filtered). If `save_frames=True` every video frame will be saved as image together with the predicted markers. You can watch them, e.g., by loading the folder containing all images into [ImageJ](https://imagej.nih.gov/ij/). To check the performance of the results, I found it much more useful to be able to scroll through each image rather than just watching a video (e.g. .mpg4). (Note: DLC will still make a video from the saved images. The resulting video looked very bad in my case. However, the video resulting when calling this function with save_frames=False looked fine).

_Check if FFmpeg is installed when 'Command 'ffprobe -i "xxxxxxxxxxxxx" -show_entries format=duration -v quiet -of csv="p=0"' returned non-zero exit status 1.' pops up. Link: https://ffmpeg.org/ and add its directory to the environmental variable: click on PROPERY in THIS PC on the top left corner and open 'Advanced system settings'. Click on Environment Variables and double click 'path' to add the directory:'C:\ffmpeg\bin'_

# Steps to retrain the network if results are unsatisfactory
1. Choose the video(s) to use for retraining (you will only use a few frames of each). These are typically those where the results were bad. You don't need to add all bad videos if they look similar and the errors were qualitatively similar.
2. Perform steps 1-6 from [2. Run DLC to label videos](https://github.com/sylviaschroeder/PupilDetection_DLC/wiki#2-run-dlc-to-label-videos).
3. `videos = [_list of paths to the videos you want to use for retraining_]`
4. `deeplabcut.add_new_videos(config_path,videos)`
5. `deeplabcut.extract_outlier_frames(config_path, videos, outlieralgorithm='manual')` (if you want to choose each frame manually using a GUI) or `deeplabcut.extract_outlier_frames(config_path, videos, outlieralgorithm='uncertain')` (you may want to check this function in detail to more other options for finding good frames for retraining)
6. `deeplabcut.refine_labels(config_path)`. This will open GUI where you can load the previously selected frames and put the markers on each frame. Be careful to use locations for each marker that are similar to the locations I used (see the image above; more examples [here](https://github.com/sylviaschroeder/PupilDetection_DLC/tree/master/DLC%20data/Pupil-Sylvia-2020-04-27/evaluation-results/iteration-0/PupilApr27-trainset95shuffle1/LabeledImages_DLC_resnet50_PupilApr27shuffle1_1030000_snapshot-1030000)). Learn how to use the GUI [here](https://github.com/DeepLabCut/DeepLabCut/blob/master/docs/UseOverviewGuide.md#optional-refinement-of-the-labels-with-our-gui).
7. `deeplabcut.merge_datasets(config_path)`
8. (optional) `deeplabcut.check_labels(config_path)` (this will save the labelled frames as images so you can check whether everything was correct)
9. `deeplabcut.create_training_dataset(config_path)`
10. `deeplabcut.train_network(config_path)`
11. `deeplabcut.evaluate_network(config_path,plotting=True)`
12. Perform steps 7-11 from [Steps to run trained network on your videos](https://github.com/sylviaschroeder/PupilDetection_DLC/wiki#steps-to-run-trained-network-on-your-videos)