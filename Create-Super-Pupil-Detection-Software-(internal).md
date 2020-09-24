# How to merge data from several users and train a new network (Adam)

1. Create a new project and input the directory of all the videos from different datasets(they need to be local and use 'copy_videos=True' is a way) that we want to first train the network and edit the bodyparts to pupil_top, pupil_bot, pupil_nasal, pupil_temporal, lid_top, lid_bot.
2. There will be folders for each video in the labeled-data folder. Move the folders of the already labeled frames (one .csv file, one .h5 file, and the images of the extracted frames) to this folder and replace them.
3. Edit the spreadsheets of labeled frames:
   * Open the CollectedData_scorer.csv file from the folder of the labeled video and move the columns to the order as the new 
     project bodyparts order and change the scorer name to the new project scorer name. Change the scorer in the .csv file name 
     to the scorer of the new project. (eg. CollectedData_Anwar.csv to CollectedData_Adam.csv)
   * Delete the CollectedData_scorer.h5 file in the same folder.
   * Repeat this in every folder of the labeled videos.
   * After organising the labeled_data folder, you need to use `deeplabcut.convertcsv2h5(config_path)` to convert the .csv file 
     and add a .h5 file to every folder of the labeled video (it will ask yes/no to permit conversion of each .csv file).

4. Then you are all set! You can train the dataset now.

# How to train DLC to crop videos automatically (Qi)

# How to add new labels/markers (Qi)
[Forum](https://forum.image.sc/t/adding-more-bodyparts/28252/2)
[Forum post](https://github.com/DeepLabCut/DeepLabCut/issues/506)

# How to label frames consistently (Qi)
The pupil of the mouse in your video(s) might change its size and orientaiton with time and activities. Thus, how we can label points on pupil consistently among different frames is very important for the network training. 

What points should be labelled

Firstly, we would like to introduce how many points and what points should be labelled on the eye for each frame. There are eight points that we would like to suggest ---- four points marked on the pupil and four points on eyelids & eye-corners.

Four Essential Points Labelled on Pupil

There are four essential points should always been labelled:

1)the left-side of the pupil

2)the right-side of the pupil

3)the top of the pupil

4)the bottom of the pupil

【However, as your videos may include both right- and left-side of eyes, it is confusing by just stating the "left-side"/"right-side" of the pupil. So the names of the labelling points we recommend are:】

Name of the four essential points

1)pupil_nasal : referring to the point that close to the nose (no matter it is the right eye or left eye)

2)pupil_temporal: referring to the point that close to the temple.

3)pupil_top: the top of the pupil

4)pupil_bottom: the bottom of the pupil

【You can change the name of the point by editing config file】

Four Additional Points Added on the Eyelids and Eye Corners

There are four additional points could be added on the eyelids and eye corners, which can provide a better idea of the orientation of the eye:

5)lid_top: the top of the eye lid

6)lid_bottom: the bottom of the eye lid

7)corner_nasal: the eye corner that close to the nose

8)corner_temporal: the eye corner that close to the temple

Example shown below: 

How Points can be labelled consistently

Secondly, we would introduce how/ where to mark these points, especially for the four points on pupil, among different frames.In order to be consistent, four essential pupil labels should be marked according to the two eye-corner labels.

Labelling of "pupil_nasal" and "pupil_temporal"

After you labelled the point "corner_nasal" and "corner_temporal", imagine you draw a line through these two points. And when you try to mark "pupil_nasal" and "pupil_temporal", you estimate a new imaginary line. Then, these two imaginary lines should be approx. parallel with each other, like the example below:



Labelling of "pupil_top" and "pupil_bottom"

Again, imagine to draw a line through "pupil_top" and "pupil_bottom". The imaginary line through "pupil_top" and "pupil_bottom" should be approx. perpendicular to the line of "pupil_nasal" and "pupil_temporal".Example shown below:



# Integrate IBL data (Anwar)

# Useful links
* Learn basics of DLC: [Project Manager GUI](https://github.com/DeepLabCut/DeepLabCut/blob/master/docs/functionDetails.md#a-create-a-new-project), [demo Jupyter Notebook](https://github.com/DeepLabCut/DeepLabCut/blob/master/examples/Demo_yourowndata.ipynb)
* [Merging training sets](https://forum.image.sc/t/merging-deeplabcut-training-sets/28140)
* [IBL white paper on video hardware and software](https://docs.google.com/document/d/e/2PACX-1vS2777bCbDmMre-wyeDr4t0jC-0YsV_uLtYkfS3h9zTwgC7qeMk-GUqxPqcY7ylH17I1Vo1nIuuj26L/pub)