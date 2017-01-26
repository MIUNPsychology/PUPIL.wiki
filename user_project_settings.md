# Project settings

Having created scenes and assigned them to blocks we can finish up our project by setting global
options. To open this window go to the scene list window and click “Globals”.

![project settings](project-globals-1.png)

## Text screens

As an alternative to creating text scenes, text can be shown before and after the project is run. In the
setting window these are called “instruction screen” and “thank you screen”.

To enable one of these screens check the checkbox and enter text in any or all of the provided text
boxes.

The text here will be showed first and last in the project, independent of randomization and block
settings

## Redirecting

The normal behavior of the system is to show a popup window with a message informing the
respondent once all scenes have been displayed.

As an alternative, the system can redirect the web browser to another web page. In order to do so,
enter the address in the “URL to redirect to” text box. If left empty, the system will go with the
default behavior.

## Layout area

When laying out images, PUPIL will normally use all available screen space. However, this will
cause the project to look different depending on the screen size of the respondent. It may also look
strange on very large monitor.

As an alternative, it is possible to specify an area centered on the screen. If specified, PUPIL will
lay out all images within these boundaries.

To go for this approach, specify width and height (in pixels) in the width and height text boxes. If
left at 0, the entire screen space will be used.

## Pauses and feedback

Normally, all scenes are displayed with no delays. However, it is possible to specify both that there
should be a pause with a feedback and a random delay before the next scene is displayed.

For feedback, the easiest approach is to check “flash green” and “flash red”. If these are checked,
the entire screen will be red or green respectively for a short period of time after a scene is
responded to.

For pauses, an empty screen can be shown between each scene. To enable this, check the “random
white pause” checkbox and decide between what time intervals the pause length should be
randomized. The min/max numbers are specified in milliseconds.

As an alternative to the red/green/empty screens, it is possible to instead display an image centered
on the screen. To specify this, use the “use image instead of single color” drop-down boxes. In order
to select an image, it has to have been uploaded using the normal stimulus material upload approach
(see above).

## Randomization

For randomization, note that the “display policy” and “subset” settings conflict with the block
randomization settings. These options will be removed in a future version.

To randomize the order in which blocks are shown, check the “randomize blocks” checkbox.

To ensure that an image is only shown once within the entire project, check the “splice category”
checkbox. Note that this can lead to problems if there are too few images within a category.


