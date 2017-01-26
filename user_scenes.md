# Scenes

At this point you should be back at the project list. The “myproject” project should still be marked
in the list. If not, mark it.

Click on the “edit” button. The scenes list window appears:

![Project details](project-details-1.png)

The main purpose of this window is to manage scenes, but there are some other functions too. The
“blocks”, “globals” and “batch replace materials” will be discussed in later sections.

In order to create a scene you need to decide two things: The “scene type” and the “pattern”.

## Types of scenes

The following scene types are available:

* SI – Static Image. A scene consisting only of image material. Images are selected explicitly
so that one specified image always appears in a designated position.
* SCRI – Static Category, Random Image. A scene consisting only of image material. Here
categories are tied to positions on the screen. When the scene is displayed, an image is
picked at random from the category.
* SOSI – Static Option, Static Image. A scene consisting of image material and (optionally)
lines of text describe possible options to choose between for the user. For the image
material, images are chosen explicitly so that a specific image always appears in a
designated position.
* SORI – Static Option, Random image. A scene consisting of image material and (optionally)
lines of text describe possible options to choose between for the user. In the image material,
categories are tied to positions on the screen. When the scene is displayed an image is
picked at random from the category.
* Text-based. An information screen only consisting of text.

The scene types and how to use them will be discussed in more detail below.

## Patterns

A pattern is a set template for how material is laid out on a scene, ie on what position on the screen
an image is show. Currently there are 14 defined patterns, here listed together with how many
images they require in total.

|Pattern name     |Number of images |
|-----------------|-----------------|
|Single center    |1                |
|Single stretched |1                |
|2x1              |2                |
|3x1              |3                |
|1+2              |3                |
|2+1              |3                |
|2x2              |4                |
|4 as plus        |4                |
|5 as x           |5                |
|5 as plus        |5                |
|3 x 2            |6                |
|3+1+3            |7                |
|3+2+3            |8                |
|3x3              |9                |

The following table demonstrates how the patterns are laid out in practice.

![scene types](scene-types.png)

A pattern has to be chosen when creating a scene, as it determines how many images are tied to the
scene. This is also the only way to control the layout of the scene, apart from the fundamental
layout determined by the scene type.

In the following sections, the pattern “2x2” has been chosen, and the scene type is varied.

![create scene](createscene.png)

In the image pattern drop-down box, the number in parenthesis is the number of images required for
the pattern.

## SI - Static Image

In the static image scene type we lay out exact images in specified positions. The scene will thus
always look the same and there is no randomization. When entering the scene settings we get empty
fields for each of the required images. Since the pattern requires fours images, we have four lines of
images to specify:

![create static image](create-static-image.png)

In our example we want the respondent to find a spider amongst a set of rabbits. For the first three
lines we thus first mark the rabbit category and select a rabbit image. After having selected the
rabbit image we click on the “image” button, for example “image 1” to fill the first line. For the
final line we click the spider line, select a spider image and click the image 4 button.

![create static image 2](create-static-image-2.png)

Since scenes will be showed in alphabetical order unless we enable randomization, we set the scene
name to something including a number. Further, we set the correct answer to 4 since that is the
image that should be found. Finally we set the timeout to 2000 milliseconds. If the respondent
doesn't click anything within two seconds, the scene is marked as a fail. Once done with the
settings, click create. The scene now appears in the scene list:

![new scene](project-details-new-scene.png)

## SCRI - Static Category, Random Image

The next scene type is the “Static Category, Random Image”. It looks basically the same as the
static image, but here we lay out categories in designated position and randomly pick an image from
the category each time the scene is displayed. The scene will thus look different between trials. This
is likely the most commonly used scene type.

![scri 1](create-scri-1.png)

We will create a scene with three rabbits and one spider. Thus we select rabbit and click the image
button for each line that should be a rabbit line. Then we select spider and click the remaining line.


![scri 2](create-scri-2.png)

The only option otherwise differing from the static image scene type is the “ensure unique images”,
which is pre-selected. If this is checked, the system will ensure that the same image cannot be
displayed more than once within the same scene. Note that this will result in an error when running
the experiment if there are not enough images within a category to fill the scene.

## SOSI - Static Option, Static Image

In the “Static Option, Static Image” we combine the basic static image scene with textual options.
These can be of a different number than the images. Schematically, the scene will look like this:

![sosi pattern](sosi-pattern.png)

At the top (1) we layout images as with the previous scene type. Then we have a lead text (2),
usually a question. Finally we have a number of possible answers (3) each with a key and a text
string. When creating a scene the settings window will look like this:

![create sosi 1](create-sosi-1.png)

The number of image lines are set up as with the previous scenes, but we also have a column with
option texts. The number of options can be changed by editing the text box and clicking “set”.

A finished scene could look like this:

![create sosi 1](create-sosi-1.png)

Here we have laid out images as before but created three options and written a lead text. Since any
key is valid, we have left the “correct answer” as “~”, which means any answer will be marked as
correct.

## SORI - Static Option, Random Image

The “Static Option, Random Image” is the category correspondent of the scene type with options. It
works the same as SOSI, but here we lay out categories rather than images:

![create sori](create-sori.png)

## Text-based

The odd bird in the collection is the text-based scene. Here we do not lay out any images at all.
Instead we only show a set of text strings. The strings will be centered on the screen when displayed
to the respondent.

![create text](create-text.png)

Each line in the text field above will end up as a separate line of text on the scene as displayed to
the respondent.

## Cloning scenes

Manually creating scenes can be tedious. Luckily it's possible to clone a scene and, if necessary, edit
the clone.

![clone 1](clone-1.png)

Here I have created a 2x2 SCRI scene with a spider in the top left position and rabbits in the other
positions. Since we want scenes with spiders in each position respectively, we mark the line with
the scene, enter a new name in the “new name for clone” box and click “copy”. Repeat for each
position.

![clone 2](clone-2.png)

Having made the copies, we can mark a scene and click “edit”. A window looking like the create
scene window will pop up and we can change the scene as applicable. Having made the changes we
can then clone the scenes again to get the number of scenes we want to display to the respondent.
Here we plan on ensuring each position is shown to the respondent five times:

![clone 3](clone-3.png)


