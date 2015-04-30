###**_By: Kieran Bingham_**
## What is Git and GitHub?   
**Git** is a Source Control Manager (SCM) which was originally written in 2005 by the Linux development community (and in particular Linus Torvalds, creator of Linux), for their own use.<sup>[ref](http://git-scm.com/book/en/v2/Getting-Started-A-Short-History-of-Git)</sup> Since then, it's become extremely popular for programing projects, from small to large.     
        
"Why would we use Git?" you say, "Why not just save our code on our hard-drives?" Well, that would work fine if we just used one computer, however, as a robotics team, we use MANY different computers. Git allows us to transport our code from computer to computer, and sync up any changes we make with the rest of the team.     
      
Git also takes care of versioning for us. 
> Versioning is the creation and management of multiple releases of a product, all of which have the same general function but are improved, upgraded or customized... Version control is the practice of ensuring collaborative data sharing and editing among users of systems that employ different versions of a product. <sup>[ref](http://searchsoftwarequality.techtarget.com/definition/versioning)</sup>     
    
Essentially, versioning allows us to track changes to our program. This is useful because you can use Git to check if you are a version behind and need to update. It can also be used to undo any changes or mistakes that are made, such as code that breaks the program, or someone accidently deleting everything.     
      
Git can be used on any computer locally, but is most useful when connected to a remote server so code can be shared across multiple devices. This is where **GitHub** comes in. GitHub gives us remote server space to host our Git repositories on. By hosting a repository on GitHub, we can pull (retrieve), and push (submit), code to, and from the cloud, on any computer. It also provides additional capabilities integrated with repositories, such as simple Wikis (like this one), and issue management (bug & change request tracking). Also, through **FIRST**, our robotics team receives a commercial-level service for free, and free is awesome.   

## Getting Started
### Accounts 
To use GitHub you need an account. You can either make your own or you can use one of the accounts we have pre-made for the robotics team. Once you have an account, you can be added to our [LDHSS Robotics](https://github.com/LdhssRobotics/) organization. 

### Making an account
At the top right hand side of the GItHub homepage, there is a button that says sign up. Once you are there you fill out the information that they ask for. Make sure that you use a professional username, remember, you might want to one day show this to potential employers. 

### Getting added to Raven's Robotics    
You can get added to the Raven's Robotics organization by anyone who is a current 'owner' of the organization. Once you have been sent an invitation, you need to go to our organization's homepage to accept it, I'll link to it [<u>HERE</u>](https://github.com/LdhssRobotics). If you can't find an owner to add you, you can use one of our pre-made ravens accounts to add yourself.

### Using the pre-made raven accounts
For the 2015 season we created a handful of accounts for use with ravens robotics. The accounts are called swteam 1-6, (sw - SoftWare). These accounts are for the software team to use if they do not have their own accounts, or if they are using one of our teams laptops and don't want to leave their account logged on. To get the login information talk to Morrison, one of the mentors or E-Mail one of the former team members.    
![swteam accounts](https://github.com/LdhssRobotics/How-Tos/blob/master/Wiki%20recorces/src/swteam-list.jpg)
      
### Creating a repository 
Creating a repository is really simple. On the Raven's Robotics main page there should be a new repository![+ New Repository](https://github.com/LdhssRobotics/How-Tos/blob/master/Wiki%20recorces/src/new%20repo%20button.jpg) button.  Simply click on this button to create a new repository. This new repository can ether be made private or public. Public repositories can be seen by anyone, however you can still control who commits to them. With a private repository only people who are members of Ravens Robotics will be able to see the contents of the repository. However we can only have a certain amount of private repositories, so they shouldn't be used all the time. Once you create the repository in GitHub, you then need to clone it to the computer you want to use it on. 
![Under construction](https://github.com/LdhssRobotics/How-Tos/blob/master/Wiki%20recorces/src/New_repo.jpg)

## Cloning a Repository 
Cloning a repository is to make a copy of it and all of its included resources, like:
 - Directory structure
 - source files (`*.cpp`, `*.h`, etc.)
 - Eclipse project files (`.settings` folder, `.project` & `.cproject`, and `build.*`)

We also get _metadata_ with all the history of changes that were ever made in or synchronized to the remote repository. This appears as a hidden directory `.git`. Generally we only clone a repository when we want to use it on a new machine that doesn't have it already. If you simply want to get the most up to date version see PULLING.  
### Clone Using Eclipse
You have many options for how to do this, but in this guide we'll use the [Eclipse eGit extension](http://wiki.eclipse.org/EGit), which is included in Eclipse Luna.

        File > Import... > Git > Projects from Git

  [[https://github.com/LdhssRobotics/How-Tos/blob/master/images/Eclipse%20Import.png]]

  Click 'Next' to proceed to 'Select Repository Source'. Select 'Clone URL', then 'Next' to open the 'Source Git Repository' dialog.

  You can find the Clone URL for the master repository in GitHub, on the right hand side. Make sure you are getting the HTTPS version.

  [[https://github.com/LdhssRobotics/How-Tos/blob/master/images/Github%20Clone%20URI.png]]

  Copy that value, and paste it into the "Location / URL" field in the Eclipse dialog. Enter the GitHub credentials that will be used by this development machine. Each of our laptops should use a unique GitHub id, like the [swteam](https://github.com/LdhssRobotics/How-Tos/wiki/Git-and-GitHub-Kieran#using-the-pre-made-raven-accounts) accounts. People working on their own machines should use their own GitHub account. See [Getting Started](https://github.com/LdhssRobotics/How-Tos/wiki/Git-and-GitHub-Kieran#getting-started) for more info on accounts. 
  
  [[https://github.com/LdhssRobotics/How-Tos/blob/master/images/Import%20Projects%20from%20Git%20Dialog.png]]

  Click 'Next' to go to the 'Branch selection' dialog (should select all) then 'Next' again to get to the 'Local Destination' dialog.

  This is where you chose where the remote Git repository will be cloned on the local machine (where you will put the cloned files). You should select a folder that does not currently contain an Eclipse project. 

  [[https://github.com/LdhssRobotics/How-Tos/blob/master/images/Local%20Destination%20dialog.png]]

  Our project repository contains an Eclipse project, so make sure you import it as such.

  [[https://github.com/LdhssRobotics/How-Tos/blob/master/images/Cloning%20project.png]]

# Git operations
## Getting updated code
### Git Fetch

### Git Pull
Pulling is the operation we use to take a new version of our code and merge it with our existing code. Essentially it does a `git fetch` followed by a `git merge`. It _should_ automatically change the parts of your code that need to be changed so that you have the most updated version. Sadly it isn't always that simple, although it usually  is.  

### Troubleshooting 

## Learn more about Git

Sometimes learning just the basics isn't enough. Here are a few resources that will help you start down the road to really learning about source control, focused on Git. I HIGHLY recommend the first one, it is really useful to be able to use git from command line. Also it will help you better understand the things I have talked about here and learn them, the best way to learn is to do. 

 - <b>[Got 15 minutes and want to learn Git? Try this interactive tutorial from Code School!](https://try.github.io)</b>
 - [Learn Version Control with Git](http://www.git-tower.com/learn/)
 - [Lots more!](https://www.google.ca/search?q=learn%20git&rct=j)
 - ***[THE BOOK](http://git-scm.com/)***  
 - You could also contact me for more info    

## Contact me
You can email me any questions at **<u>kieran@binghams.ca</u>**. Just make sure to include 'Raven's    FIRST' and your name in the subject line. If asked I might even be able to come in to help with anything, from  coding or version control, to Computer Science in university, I can answer any questions you may have. 
        
## Sources    
* History of git - http://git-scm.com/book/en/v2/Getting-Started-A-Short-History-of-Git    
* Definition of Versioning - http://searchsoftwarequality.techtarget.com/definition/versioning    
* The 'Git Bible' - http://git-scm.com/doc
* Some screenshots provided by David Bingham (2015-Mentor) 
