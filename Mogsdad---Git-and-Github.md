## Wha?

**Git** is a Source Control Manager (SCM) which was originally written by the keepers-of-the-Linux-kernel for their own use.<sup>[ref](http://git-scm.com/book/en/v2/Getting-Started-A-Short-History-of-Git)</sup> Since then, it's become extremely popular for projects large & small.

We could just store the code for our robot on the hard drive of a PC. After all, that's where we're writing it. Ok, so we have several PCs, and even more developers. Each person contributes - but getting the best of all those contributions together into one place is tricky. We never know who did what. And sometimes our experiments go horribly wrong, and we have trouble recovering our code... Oh - is _that_ what this is all about?

Code can be _branched_ off, so that a programmer can work on a single problem or experiment without getting affected by what other programmers are doing - then they can decide to push the perfected code back to the main branch OR toss the junk without further investment of time or effort. Pretty cool. 

Git can be run on any machine. But it becomes more powerful when there is some way to replicate the source code in many places. (Like all our robotics laptops.) To do that, we could use a Git server that each separate copy could push and pull changes to & from.

Enter **Github**, which is a large-scale hosting service for Git repositories. Because of its scale, it is much more reliable than a single server would be. It also provides additional capabilities integrated with repositories, such as simple Wikis (like this one), and Issues management (bug & change request tracking). Bonus: Through _**FIRST**_, our club receives a commercial-level service for free. Free == Good.

<!-- image tag for "Github Organizations", placed here for visual alignment. -->
<img align="right" height="250px" src="https://github.com/LdhssRobotics/How-Tos/blob/master/images/Group%20People.png">

### Github Organizations

Individual users can be grouped together, and given access to projects that are owned by the organization (instead of a single user), and optionally closed to outsiders. Our organization is [LdhssRobotics](https://github.com/LdhssRobotics).

Our organization has been created with a handful of psuedo-users as members. These are intended for team use on the development laptops. (swteam-1 through swteam-6) Team members who have their own Github accounts can also be invited to be members in the year(s) that they are active participants.

## Creating a repository

These are the recommended steps for creating a new repository in the [LdhssRobotics](https://github.com/LdhssRobotics) group. If you're copying an existing repository that already contains code that you want to modify, see [Cloning a repository](#cloning-a-repository).

 1. Start process in Github. <img  src="https://github.com/LdhssRobotics/How-Tos/blob/master/images/Ravens%20Robotics%20Club.png">

 2. Complete the Create New Repository dialogue. <sup><sub>Can you find the typo?</sup></sub>
 <img height="500px" src="https://github.com/LdhssRobotics/How-Tos/blob/master/images/Create%20a%20New%20Repository.png">

  Next, we are going to get "real code" into the new repository. For that, we work locally on a development machine.

 3. Clone the Github repository to your target machine. You have many options for how to do this, but in this guide we'll use the [Eclipse eGit extension](http://wiki.eclipse.org/EGit), which is included in Eclipse Luna.

        File > Import... > Git > Projects from Git

  [[https://github.com/LdhssRobotics/How-Tos/blob/master/images/Eclipse%20Import.png]]

  Click "Next" to proceed to "Select Repository Source". Select "Clone URI", then "Next" to open the "Source Git Repository" dialog.

  You can find the Clone URI for the master repository in GitHub, on the right hand side, for example:

  [[https://github.com/LdhssRobotics/How-Tos/blob/master/images/Github%20Clone%20URI.png]]

  Copy that value, and paste it into the "Location / URI" field in the Eclipse dialog. Enter the GitHub credentials that will be used by this development machine. Each of our laptops should use a unique psuedo-id. People working on their own machines should use their own GitHub credentials.
  
  [[https://github.com/LdhssRobotics/How-Tos/blob/master/images/Import%20Projects%20from%20Git%20Dialog.png]]

  Click "Next" to go to the "Branch selection" dialog (should select all) then "Next" again to get to the "Local Destination" dialog.

  This is where you chose where the remote Git repository will be cloned on the local machine. You should select a folder that does not currently contain an Eclipse project. (There is a [discussion about this](http://wiki.eclipse.org/EGit/User_Guide#Considerations_for_Git_Repositories_to_be_used_in_Eclipse) in the eGit documentation. Good luck with that.)

  [[https://github.com/LdhssRobotics/How-Tos/blob/master/images/Local%20Destination%20dialog.png]]

 4. Create your Eclipse project in the cloned directory. (e.g. copy files, or use the project wizard) Adjust file and directory names as desired.

 5. If there are any files that should be skipped by Git (temporary files, for example), make sure that the `.gitignore` file is properly configured for that.

 6. [Add the submodules](http://wiki.eclipse.org/EGit/User_Guide#Adding_a_Submodule) (folders) to the local repository, and commit them.

 7. Push the local repository to Github. (Right-click local repository > Team > Synchronize.)

  Now, you're ready to clone the Github repository to other machines.

## Cloning a repository

To get a copy of the files in a remote repository, we will _**clone**_ it. As the name implies, we will end up with an exact copy of the remote repository, with the following _data_:

 - Directory structure
 - source files (`*.cpp`, `*.h`, etc.)
 - Eclipse project files (`.settings` folder, `.project` & `.cproject`, and `build.*`)

We also get _metadata_ with all the history of changes that were ever made in or synchronized to the remote repository. This appears as a hidden directory `.git`.

  [[https://github.com/LdhssRobotics/How-Tos/blob/master/images/Project%20in%20explorer.png]]

_Under construction_ But while we're waiting, it's step 3 from [Creating a repository](#creating-a-repository)


 Clone the Github repository to your target machine. You have many options for how to do this, but in this guide we'll use the [Eclipse eGit extension](http://wiki.eclipse.org/EGit), which is included in Eclipse Luna.

        File > Import... > Git > Projects from Git

  [[https://github.com/LdhssRobotics/How-Tos/blob/master/images/Eclipse%20Import.png]]

  Click "Next" to proceed to "Select Repository Source". Select "Clone URI", then "Next" to open the "Source Git Repository" dialog.

  You can find the Clone URI for the master repository in GitHub, on the right hand side, for example:

  [[https://github.com/LdhssRobotics/How-Tos/blob/master/images/Github%20Clone%20URI.png]]

  Copy that value, and paste it into the "Location / URI" field in the Eclipse dialog. Enter the GitHub credentials that will be used by this development machine. Each of our laptops should use a unique psuedo-id. People working on their own machines should use their own GitHub credentials.
  
  [[https://github.com/LdhssRobotics/How-Tos/blob/master/images/Import%20Projects%20from%20Git%20Dialog.png]]

  Click "Next" to go to the "Branch selection" dialog (should select all) then "Next" again to get to the "Local Destination" dialog.

  This is where you chose where the remote Git repository will be cloned on the local machine. You should select a folder that does not currently contain an Eclipse project. 

  [[https://github.com/LdhssRobotics/How-Tos/blob/master/images/Local%20Destination%20dialog.png]]

  Our project repository contains an Eclipse project, so make sure you import it as such.

  [[https://github.com/LdhssRobotics/How-Tos/blob/master/images/Cloning%20project.png]]


## Learning about Git

Sometimes cookbook instructions aren't enough. Here are a few resources that will help you start down the road to really learning about source control, focused on Git.

 - [Got 15 minutes and want to learn Git?](https://try.github.io)
 - [Learn Version Control with Git](http://www.git-tower.com/learn/)
 - [Lots more!](https://www.google.ca/search?q=learn%20git&rct=j)
 - And not least but last: ***[THE BOOK](http://git-scm.com/)***