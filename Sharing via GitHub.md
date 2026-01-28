# Sharing via GitHub

I'm using Antigravity, which seems to work very much like Atom/Pulsar in these respects, so hopefully you can find what to do, even if they look a bit different.
This assumes you have an IDE (like any of the above) to manage your ssh keys, and that you trust it to do so. If you want to figure out some other system, that's fine, just so long as git can authenticate with git@github.com: URLs.

In Antigravity you can see your file structure here:
![where to click to see files](images/wrtGitHub/IMG_20260128_092604432_HDR.jpg) 

and your repository information here:
![where to click for repo info](images/wrtGitHub/IMG_20260128_092610990.jpg) 

Click on that one, then look for a function like this one, to publish to github.
![click here to publish to GitHub](images/wrtGitHub/IMG_20260128_092620366_HDR.jpg) 

it will ask for your authorization
![alt text](images/wrtGitHub/IMG_20260128_092636903_HDR.jpg) 

Keep going through that process until you get to this:
![alt text](images/wrtGitHub/IMG_20260128_092857542.jpg) 

Once authorized, you'll have a couple options:
![alt text](images/wrtGitHub/IMG_20260128_092908701_HDR.jpg) 

I recommend going private, unless you want no control over who will be able to see this data. You will need to share the URL and explicitly give specific accounts permissions, but this is probably worth it.

I now have my previously Hard Drive only Git repository available online:
![alt text](images/wrtGitHub/IMG_20260128_093011093.jpg) 

Look for this page, and copy this text:
![alt text](images/wrtGitHub/IMG_20260128_093044071_HDR.jpg) 

Again, if you need *https*, you're on your own for authentication; I strongly recommend *ssh*; keep your passwords out of shared configuration files, please!.

With [A-Z+T] CLOSED: Find the file in your data repository (with your computer and username, if there are multiple) that ends with *CheckDefaults.ini*:
![alt text](images/wrtGitHub/IMG_20260128_093122666.jpg)

Open that file, and paste the text you copied underneath under the _giturls_ section, like this:
![alt text](<images/wrtGitHub/Screenshot from 2026-01-28 05-42-29.png>)

Two important points:
1. make sure it goes under _giturls_, not _aztrepourls_, nor anywhere else.
2. give a name for this variable (any name; I chose Thing1), then separate the name from this value with *' = '*; that is a space, and equals sign, and another space. There is some leniency with the formatting here, but it may not work if you don't do it this way.

THEN open [A-Z+T], and find _Share data_ in the context menu (it says _to USB_, which is also a good idea, but not necessary for internet sharing —but it is one command to do both, for now. If you don't have a USB to insert and use for data syncs, just cancel when asked and it will continue to the other URL.)
![alt text](images/wrtGitHub/IMG_20260128_093357442.jpg) 

You'll see (if you look) in the log the connection happening:
![alt text](images/wrtGitHub/IMG_20260128_113211472.jpg) 

Then confirm online that the commit was shared with Github:
![alt text](images/wrtGitHub/IMG_20260128_113309355.jpg)

That's it. A−Z+T manages commits, so you shouldn't have to, and it should share those commits whenever you are connected to the internet and it tries (currently boot, shutdown, and when you click on "Share data with USB".)

[A-Z+T]:  https://github.com/kent-rasmussen/azt
