For people who want to know what the [A-Z+T] looks like (without running it, that is), this page provides a number of screenshots.
These will almost certainly go out of date quickly as the user interface changes, but I'll try to keep these relatively current.

These images should be current as of June 2022.

### First Run
The first time you run [A-Z+T], you need to tell it what database you want to work on (see [Selecting a LIFT database](#selecting-a-lift-database), below).

# The Task Main screen
When you open [A-Z+T], you will see (after the splash) the main window for the task you are on, e.g., sorting tone:
![Sort Tone task main screen](images/SortT.png)

The upper left contains prose status, and the right contains a status table, both of which the user is free to ignore. All the user needs to do here is press the big button to start the task. If you want to change any settings before doing that, see [Changing Settings](#changing-settings), below.

If you want more details, you can get the following status table version through the `Show details` context menu item:

![Sort Tone task main screen](images/SortT_details.png)

Each version of this table probably contain too much information for some users, though also too little for others.

Much of the above is the same from one task to another, though I try to show only settings relevant the task at hand.

# Sorting Tone
When you click sort, [A-Z+T]'s internal logic sends you to one of three pages. If you have data to sort, you see this:

![SortT_sort](images/SortT_sort.png)

Then, if you have sort groups unverified, you see this:

![SortT_verify](images/SortT_verify.png)

Then, if you have any groups that are not marked as distinct, you see this:

![SortT_join](images/SortT_join.png)

# The Task Chooser
In any Task, there is a "Tasks" button in the upper right, which gives the user access to the task chooser, which is divided into three sections. Each of these has buttons relevant to the progress of your project (i.e., initially, fewer than in these screenshots). If you come there from a data collection task, you will see something like this:

![Data Collection](images/TC_collection.png)

If you click on 'Analyze' in the upper right (or come here from an analysis task), you will see something like this:

![Analysis Tasks](images/TC_analysis.png)

Each of these has a big 'Reports' button, which gives you this page:

![Reports](images/TC_reports.png)

# Defining a new Tone Frame

When you ask (or are asked) to define a tone frame, you first get a request for its name:

![DFname](images/DF_name.png)

You are then presented with a blank frame to fill in as you like:

![DFname](images/DF_nameonly.png)

You can select which field the frame should apply to (plural and imperative will also be here, if in your database):

![DFlxlc](images/DF_lxlc.png)

To fill in what you want before the lexical form, click to the left of \<xyz word\> to get this dialog:

![DFlangBefore](images/DF_langBefore.png)

To fill in what you want after the lexical form, click to the right of \<xyz word\> to get this dialog:

![DFglAfter](images/DF_glAfter.png)

You can skip a gloss language by clicking `X`, resulting in this kind of window:
![DF_glossSkipped](images/DF_glossSkipped.png)

Once you have filled in all the appropriate fields, you can see what that looks like on data from your database, including where you have put spaces (or not) to separate words. Each time you click `Get Example` you get another example, so you can thoroughly test this frame on lots of lexical items before moving on:

![DFname](images/DF_exwData.png)

Once you select `Use \<name\> tone frame`, A-Z+T will put that tone frame definition into your settings, and set it as the current frame. Removing or editing it at this point will require expert help for most people.

# Selecting a LIFT Database

On opening [A-Z+T] for the first time, or when you select "Advanced/Change to another database" in the menu, you will see this dialog:

![New_1](images/New_1.png)

## A Language you have worked on before in [A-Z+T]
If you have opened databases on this computer in [A-Z+T] before, you will see them listed also, so you can switch between two or more databases if needed.

## A New Database

If you select "Start work on a new language" you will see this:

![New_New](images/New_New.png)

Enter your ISO 639-3 code, and the rest of the setup is mostly automatic.

## A Database you have on a USB drive repository

If you select "Copy work from a USB drive", you will see a dialog to select a folder:

![New_USB.png](images/New_USB.png)

Select the USB drive where your repository is, then select the folder that contains the repository (as in this image).

## A Database on your computer, that you haven't work on in [A-Z+T] before
And if you select "Select another database on my computer", you will see a dialog to select a file:

![New_HD](images/New_HD.png)

You should enter the directory and select on the LIFT file, like this:

![New_HDfile](images/New_HDfile.png)

## A Demo Database

If you want to **create** a demo database, select "Make a demo database to try out A-Z+T", and it will load the demo template (currently the CAWL template) and then you will see a dialog to select a file:

![New_Demo](images/New_Demo.png)

Select the language you want to create a demo database for, and A-Z+T will
- create a database for you with forms populated from the CAWL gloss entries for that language (this takes time).
- Restart with that database.

N.B.: If you select "Keep this as gloss language", these forms will remain in the gloss fields, as well, so you can see what monolingual glossing would look like.

N.B.: To **use** this database in the future, just select it from the list. As a Demo, A-Z+T does not assume you will want that database on next boot.

# Changing settings
If one is so inclined to change settings, there are two basic principles:
1. click on a table cell to go there
2. click where a setting is displayed to change it.

All options depend on what is actually in your database (e.g., glossing languages, lexical category labels, and syllable profiles).

For instance, the first line is the user interface language, which is English above. click on that to get a this dialog, so select another:

![UIlang](images/Q_UIlang.png)

The second line is the language being analyzed. If it isn't named (if it says "Language with code [xyz]"), the click on it to get this dialog, to give it a name:

![langname](images/Q_langname.png)

If the language has already been named, and if there are multiple (non-gloss) languages in your database, clicking on it lets you choose between them:

![UIlang](images/Q_analang.png)

Clicking on the "Meanings in ..." line gives you this (if you click on the first language):

![Gloss1](images/Q_gloss1.png)

or this (if you click on the second language):

![Gloss2](images/Q_gloss2.png)

Clicking on the syllable profile gives this:

![profile](images/Q_profile.png)

Clicking on the lexical category gives this:

![ps](images/Q_ps.png)

Clicking on Tone (or Consonants or Vowels depending on which page you're on) gives this:

![CVT](images/Q_cvt.png)

Clicking on the check/frame gives this:

![Frames](images/Q_frame.png)

Clicking on the framed group gives this:

![Groups](images/Q_group.png)

[A-Z+T]:  https://github.com/kent-rasmussen/azt
[WeSay]:  https://software.sil.org/wesay/
[FLEx]: https://software.sil.org/fieldworks/
[LIFT]: https://code.google.com/archive/p/lift-standard/
[CAWL]: http://www.comparalex.org/resources/SIL%20Comparative%20African%20Word%20List.pdf
