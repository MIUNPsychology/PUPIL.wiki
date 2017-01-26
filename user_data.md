# Getting data

Once a set of students have run through the project, it is time to download the data. To access the
data, click “data” in the project list (after having logged in as teacher).

## Downloading all data

In the data window, click “show data”:

![data](data-1.png)

A new browser window with a table is displayed:

![data](data-2.png)

The columns in the table are:

* project: The name of the project for which you download data (this will always be the name
of the project you selected).
* Scene: The name of scene for which the following timings were measured
* student: The name of the student causing the measurement
* testcase: The case number. The first student to run through the project is test case 1, the
second test case 2. If the first student runs the project again after this, he would become test
case 3.
* time_start: A “unix timestamp” for when the scene was shown. A unix timestamps is the
number of milliseconds since january 1, 1970.
* time_end: A “unix timestamp” for when the respondent clicked a key responding to the
scene.
* time_delta: How long the scene was visible
* actual_input: What exact key the student clicked. If he clicked “a”, there would be an “a” in
the list.
* correct_input: If the input was correct. If “1” the input was correct, if “0” it was incorrect.

The easiest way to deal with the data is to simply mark everything in the browser window, select
“copy” from the edit menu, open excel and select “paste” from the edit menu.

## Making custom queries

As an alternative to using the default data download, it is possible to write custom SQL queries. To
access this functionality click “SQL” from the project list window.

![sql](sql-1.png)

It is beyond this manual to explain how SQL works. It is recommended that the casual user stay
away from this or ask a person knowledgable in database management for help.


