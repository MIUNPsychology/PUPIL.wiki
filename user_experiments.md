# Running the experiments

Once permissions have been granted, students can be let in to run the project.

## Distributing a link

There are two ways to lead students to the correct project. The first is to have them go the start page
of PUPIL. Once the student has logged in, he can choose the project from a list:

![project list](project-list-2.png)

The student here has to select a project and click “open project”. If all is well, the material will load
and a start project popup will be shown:

![run project](run-project-2.png)

As an alternative, the project can be selected automatically by including it in the link given to the
student.

In order to do so, use the following URL pattern:

    http://[server address]:8080/pupil/flash/experiment.jsp?project=[project name]

.. where "server address" is the ip or dns name for your server and “project name" is the name of your project, for example:

    http://freud.itm.miun.se/pupil/flash/experiment.jsp?project=myproject

(where "freud.itm.miun.se" is the server name we use at MIUN)

## Dealing with common errors

The by far most common error is that the student has not been granted permission to the project:

![permission error](run-project-fail1.png)

To fix this, grant the student permission as seen above.

Other common errors normally occur because the author of the project has clicked “ensure unique
images” in a scene setting or “splice category array” in the project setting, but there are not enough
images withing a category to fulfill the request. In order to fix this, either uncheck the option or add
enough material within the category.


