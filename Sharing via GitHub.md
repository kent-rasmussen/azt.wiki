# Sharing via GitHub

I'm using Antigravity, which seems to work very much like Atom/Pulsar in these respects, so hopefully you can find what to do, even if they look a bit different.
This assumes you have an IDE (like any of the above) to manage your ssh keys, and that you trust it to do so. If you want to figure out some other system, that's fine, just so long as git can authenticate with git@github.com: URLs.

You will see files here:
![where to click to see files](images/wrtGitHub/IMG_20260128_092604432_HDR.jpg) 

and your repository information here:
![where to click for repo info](images/wrtGitHub/IMG_20260128_092610990.jpg) 

Click on that one, then look for a function lie this one, to publish to github.
![click here to publish to GitHub](images/wrtGitHub/IMG_20260128_092620366_HDR.jpg) 

it will ask for your authorization
![alt text](images/wrtGitHub/IMG_20260128_092636903_HDR.jpg) 

Keep going through that process until you get to this:
![alt text](images/wrtGitHub/IMG_20260128_092857542.jpg) 

Once authorized, you'll have a couple options:
![alt text](images/wrtGitHub/IMG_20260128_092908701_HDR.jpg) 

I recommend going private, unless you want anyone to be able to see and share this data. You will need to share the URL and explicitly give specific accounts permissions, but this is probably worth it.

I now have my previously Hard Drive only Git repository available online:
![alt text](images/wrtGitHub/IMG_20260128_093011093.jpg) 

Look for this page, and copy this text:
![alt text](images/wrtGitHub/IMG_20260128_093044071_HDR.jpg) 

Again, if you need *https*, you're on your own for authentication; I strongly recommend *ssh*; keep your passwords out of shared configuration files, please!.

With [A-Z+T] CLOSED: Find the file (with your computer and username, if there are multiple) that ends with *CheckDefaults.ini*:
![alt text](images/wrtGitHub/IMG_20260128_093122666.jpg)

THEN open [A-Z+T], and find share data in the context menu (it says USB, which is also a good idea, but not necessary for internet sharing —but it is one command to do both, for now.)
![alt text](images/wrtGitHub/IMG_20260128_093357442.jpg) 

You'll see (if you look) in the log the connection happening:
![alt text](images/wrtGitHub/IMG_20260128_113211472.jpg) 

Then confirm online that the commit was shared with Github:
![alt text](images/wrtGitHub/IMG_20260128_113309355.jpg)

That's it. A−Z+T manages commits, so you shouldn't have to, and it should share those commits whenever you are connected to the internet and it tries (currently boot, shutdown, and when you click on "Share data with USB".)

[A-Z+T]:  https://github.com/kent-rasmussen/azt
