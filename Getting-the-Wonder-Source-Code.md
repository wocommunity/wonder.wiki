### Why?

Instead of constantly re-downloading and installing the latest Project Wonder binaries you should work directly with the latest source code. It has several advantages including:

* You'll learn a lot about WebObjects, EOF and Object-Oriented Patterns
* Easily search and browse Project Wonder
* Work with a specific revision of Project Wonder, which is key for teams, quality control and development cycles
* Add logging statements to Project Wonder so you can better understand what it is doing when tracking down hard to find bugs
* Discover the Many Hidden Treasures of Wonder™.

### Download It!

Open a terminal and navigate to a directory where you want to maintain a source "working copy" and just use the following commands to clone Wonder source to your computer.

Clone the source repository from GitHub into a new directory named "WonderSource" or whatever you'd like.

> git clone git://github.com/projectwonder/wonder.git WonderSource

If "git://" does not work for you then use "https://"

You should see output something like this:
> Cloning into WonderSource...  
> remote: Counting objects: 174269, done.  
> remote: Compressing objects: 100% (57304/57304), done.  
> remote: Total 174269 (delta 107374), reused 173934 (delta 107067)  
> Receiving objects: 100% (174269/174269), 137.94 MiB | 8.29 MiB/s, done.  
> Resolving deltas: 100% (107374/107374), done.  

Navigate into the working copy root
> cd WonderSource

If you are still using WebObjects 5.3.3, then you need to execute this git command to switch to the branch for WebObjects 5.3.3:
> git checkout --track origin/Wonder_5_0_0_Legacy

### Work with the Latest Changes - Integration Branch

The integration branch of Wonder is where the most recent fixes, additions, new features, etc., are merged in for testing and vetting by the community. By checking out integration you can benefit from all of these latest commits to the Wonder project before they are pulled into master/trunk. And the community can benefit by having another contributor to the improvement of Wonder. To work with the integration branch in Git, you will simply checkout that branch from your repository like so:
> cd WonderSource  
> git checkout integration

### Use It!

* Use Wonder source code projects in your Eclipse workspace  

The best way to make use of Project Wonder is obviously to import the source code projects directly into your Eclipse workspace. Why would you be reading this page if that isn't what you are trying to do?! Detailed instructions are here: Working with Wonder source in Eclipse  

* Build and Install Project Wonder Binary Frameworks  

For building and installing the Wonder Frameworks, please see the standard Building and Installing WO Frameworks with Ant pages.

If you have both Source Code projects and the built, Binary Frameworks installed, you need to make sure you build all source code frameworks that your project depends upon first. The standard Ant build does not do this for you. Ant builds only use binary frameworks so if the installed frameworks are not up to date your Ant build could fail, or worse, succeed but contain run-time errors.

* Build Project Wonder frameworks with Hudson/Jenkins

The ideal way to build WebObjects frameworks and applications is to use a "Continuous Integration Server" or "Build Server" like Hudson or Jenkins. This allows you to automate the often complex process of building WebObjects projects that have several dependencies on frameworks. Instructions on how to setup a Hudson/Jenkins server is are available on the Installing and Configuring Jenkins page.