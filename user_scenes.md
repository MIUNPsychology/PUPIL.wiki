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

