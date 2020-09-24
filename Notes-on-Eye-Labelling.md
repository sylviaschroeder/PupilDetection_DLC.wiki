_The pupil of the mouse in your video(s) might change its size and orientaiton with time and activities. Thus, how we can label points on pupil consistently among different frames is very important for the network training._ 
![](/Users/dawndfang/Desktop/eye_example.jpg)
# What points should be labelled

Firstly, we would like to introduce how many points and what points should be labelled on the eye for each frame. There are eight points that we would like to suggest ---- four points marked on the pupil and four points on eyelids & eye-corners.

## Four Essential Points Labelled on Pupil

There are four essential points should always been labelled:

1)the left-side of the pupil

2)the right-side of the pupil

3)the top of the pupil

4)the bottom of the pupil

【However, as your videos may include both right- and left-side of eyes, it is confusing by just stating the "left-side"/"right-side" of the pupil. So the names of the labelling points we recommend are:】

### Name of the four essential points

1)pupil_nasal : referring to the point that close to the nose (no matter it is the right eye or left eye)

2)pupil_temporal: referring to the point that close to the temple.

3)pupil_top: the top of the pupil

4)pupil_bottom: the bottom of the pupil

【You can change the name of the point by editing config file】
 
##  Four Additional Points Added on the Eyelids and Eye Corners

There are four additional points could be added on the eyelids and eye corners, which can provide a better idea of the orientation of the eye:

5)lid_top: the top of the eye lid

6)lid_bottom: the bottom of the eye lid

7)corner_nasal: the eye corner that close to the nose

8)corner_temporal: the eye corner that close to the temple

Example shown below:
![](/Users/dawndfang/Desktop/labelled_example.png)

#  How Points can be labelled consistently

Secondly, we would introduce how/ where to mark these points, especially for the four points on pupil, among different frames.In order to be consistent, four essential pupil labels should be marked according to the two eye-corner labels. 

## Labelling of "pupil_nasal" and "pupil_temporal"

After you labelled the point "corner_nasal" and "corner_temporal", imagine you draw a line through these two points. And when you try to mark "pupil_nasal" and "pupil_temporal", you estimate a new imaginary line. Then, these two imaginary lines should be approx. parallel with each other, like the example below:

![](/Users/dawndfang/Desktop/linedrawing_example.png)

## Labelling of "pupil_top" and "pupil_bottom"

Again, imagine to draw a line through "pupil_top" and "pupil_bottom". The imaginary line through "pupil_top" and "pupil_bottom" should be approx. perpendicular to the line of "pupil_nasal" and "pupil_temporal".Example shown below:

![](/Users/dawndfang/Desktop/linedrawing_example.png)


