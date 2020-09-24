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

# Integrate IBL data (Anwar)

# Useful links
* Learn basics of DLC: [Project Manager GUI](https://github.com/DeepLabCut/DeepLabCut/blob/master/docs/functionDetails.md#a-create-a-new-project), [demo Jupyter Notebook](https://github.com/DeepLabCut/DeepLabCut/blob/master/examples/Demo_yourowndata.ipynb)
* [Merging training sets](https://forum.image.sc/t/merging-deeplabcut-training-sets/28140)
* [IBL white paper on video hardware and software](https://docs.google.com/document/d/e/2PACX-1vS2777bCbDmMre-wyeDr4t0jC-0YsV_uLtYkfS3h9zTwgC7qeMk-GUqxPqcY7ylH17I1Vo1nIuuj26L/pub)