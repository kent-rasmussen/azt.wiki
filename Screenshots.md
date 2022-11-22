For people who want to know what the A→Z+T looks like (without running it, that is), this page provides a number of screenshots. 
These will almost certainly go out of date quickly as the user interface changes, but I'll try to keep these relatively current.

These images should be current as of June 2022.

# The Task Main screen
When you open A→Z+T, you will see (after the splash) the main window for the task you are on, e.g., sorting tone:
![Sort Tone task main screen](https://github.com/kent-rasmussen/azt/releases/download/v0.9.1/SortT.png)
The upper left contains prose status, and the right contains a status table, both of which the user is free to ignore. They each probably contain too much information for some users, though also too little for others. 

All the user needs to do here is press the big button.

Much of the above is the same from one task to another, though I try to show only settings relevant the task at hand. 

# Sorting Tone
When you click sort, A→Z+T's internal logic sends you to one of three pages. If you have data to sort, you see this:

![SortT_sort](https://github.com/kent-rasmussen/azt/releases/download/v0.9.1/SortT_sort.png)

Then, if you have sort groups unverifyied, you see this:

![SortT_verify](https://github.com/kent-rasmussen/azt/releases/download/v0.9.1/SortT_verify.png)

Then, if you have any groups that are not marked as distinct, you see this:

![SortT_join](https://github.com/kent-rasmussen/azt/releases/download/v0.9.1/SortT_join.png)

# Changing settings
If one is so inclined to change settings, there are two basic principles:
1. click on a table cell to go there
2. click where a setting is displayed to change it. 

All options depend on what is actually in your database (e.g., glossing languages, lexical category labels, and syllable profiles).

For instance, the first line is the user interface language, which is English above. click on that to get a this dialog, so select another:

![UIlang](https://github.com/kent-rasmussen/azt/releases/download/v0.9.1/Q_UIlang.png)

The second line is the language being analyzed. If it isn't named (if it says "Language with code [xyz]"), the click on it to get this dialog, to give it a name:

![langname](https://github.com/kent-rasmussen/azt/releases/download/v0.9.1/Q_langname.png)

If the language has already been named, and if there are multiple (non-gloss) languages in your database, clicking on it lets you choose between them:

![UIlang](https://github.com/kent-rasmussen/azt/releases/download/v0.9.1/Q_analang.png)

Clicking on the "Meanings in ..." line gives you this (if you click on the first language):

![Gloss1](https://github.com/kent-rasmussen/azt/releases/download/v0.9.1/Q_gloss1.png)

or this (if you click on the second language):

![Gloss2](https://github.com/kent-rasmussen/azt/releases/download/v0.9.1/Q_gloss2.png)

Clicking on the syllable profile gives this:

![profile](https://github.com/kent-rasmussen/azt/releases/download/v0.9.1/Q_profile.png)

Clicking on the lexical category gives this:

![ps](https://github.com/kent-rasmussen/azt/releases/download/v0.9.1/Q_ps.png)

Clicking on Tone (or Consonants or Vowels depending on which page you're on) gives this:

![CVT](https://github.com/kent-rasmussen/azt/releases/download/v0.9.1/Q_cvt.png)

Clicking on the check/frame gives this:

![Frames](https://github.com/kent-rasmussen/azt/releases/download/v0.9.1/Q_frame.png)

Clicking on the framed group gives this:

![Groups](https://github.com/kent-rasmussen/azt/releases/download/v0.9.1/Q_group.png)

# The Task Chooser
In any Task, there is a "Tasks" button in the upper right, which gives the user access to the task chooser, which is divided into three sections. Each of these has buttons relevant to the progress of your project (i.e., initially, fewer than in these screenshots). If you come there from a data collection task, you will see something like this:

![Data Collection](https://github.com/kent-rasmussen/azt/releases/download/v0.9.1/TC_collection.png)

If you click on 'Analyze' in the upper right (or come here from an analysis task), you will see something like this:

![Analysis Tasks](https://github.com/kent-rasmussen/azt/releases/download/v0.9.1/TC_analysis.png)

Each of these has a big 'Reports' button, which gives you this page:

![Reports](https://github.com/kent-rasmussen/azt/releases/download/v0.9.1/TC_reports.png)

# Defining a new Tone Frame

When you ask (or are asked) to define a tone frame, you first get a request for its name:

![DFname](https://github.com/kent-rasmussen/azt/releases/download/v0.9.1/DF_name.png)

You are then presented with a blank frame to fill in as you like:

![DFname](https://github.com/kent-rasmussen/azt/releases/download/v0.9.1/DF_nameonly.png)

You can select which field the frame should apply to (plural and imperative will also be here, if in your database):

![DFlxlc](https://github.com/kent-rasmussen/azt/releases/download/v0.9.1/DF_lxlc.png)

To fill in what you want before the lexical form, click to the left of <xyz word> to get this dialog:

![DFlangBefore](https://github.com/kent-rasmussen/azt/releases/download/v0.9.1/DF_langBefore.png)

To fill in what you want after the lexical form, click to the right of <xyz word> to get this dialog:

![DFglAfter](https://github.com/kent-rasmussen/azt/releases/download/v0.9.1/DF_glAfter.png)

Describe filling this in, and getting examples, then finish with the following:

Once you have filled in all the data, you can see what that looks like on data from your database, including where you have put spaces (or not) to separate words. Each time you click "Get Example" you get another example, so you can thoroughly test this frame on lots of lexical items before moving on:

![DFname](https://github.com/kent-rasmussen/azt/releases/download/v0.9.1/DF_exwData.png)

# Changing Databases

On opening A→Z+T for the first time, or when you select "Advanced/Change to another database" in the menu, you will see this dialog:

![New_1](https://github.com/kent-rasmussen/azt/releases/download/v0.9.8/New_1.png)

If you have opened databases on this computer in A→Z+T before, you will see them listed also, so you can switch between two or more databases if needed. 

If you select "Start work on a new language" you will see this:

![New_New](https://github.com/kent-rasmussen/azt/releases/download/v0.9.8/New_New.png)

Enter your ISO 639-3 code, and the rest of the setup is mostly automatic.

If you select "Copy work from a USB drive", you will see a dialog to select a folder:

![New_USB.png](https://github.com/kent-rasmussen/azt/releases/download/v0.9.8/New_USB.png)

Select the USB drive where your repository is, then select the folder that contains the repository (as in this image).

And if you select "Select another database on my computer", you will see a dialog to select a file:

![New_HD](https://github.com/kent-rasmussen/azt/releases/download/v0.9.8/New_HD.png)

You may need to enter the directory and select on the LIFT file, like this:

![New_HDfile](https://github.com/kent-rasmussen/azt/releases/download/v0.9.8/New_HDfile.png)
