If you want to work with the GEM code, e.g. to replicate the experiment or customize the adaptive metronome functionality to suit your needs, you will need a GitHub account. If you don't have a GitHub account and don't know where to start, here are some easy steps to follow:

1. [Create a GitHub account](http://www.wikihow.com/Create-an-Account-on-GitHub)
> store your username and password in a safe place and keep them handy for the steps to come.

2. [Download Git for your operating system](https://git-scm.com/downloads) and run the installer package.

3. On the command line, type: git config --global user.name "Your Name" 
- *be sure to replace "Your Name" with whatever you want your username to be. Your Git username that you created in step 1 would be a good option.*
> Note that there will be no output form the shell.

4. On the command line, type: git config --global user.email "your_email@youremail.com" 
- *be sure to replace "your_email@youremail.com" the email address you used when signing up for Git.*
> Note that there will be no output form the shell.

5. Via the command line, navigate to the directory in which you would like to clone GEM
> if you're not sure what directory you're currently in, type "ls" into the command line. This will output a list of files in your current directory. 
> To change locations use the "cd" command followed by the desired directory. To step up your directory hierarchy, use "cd .."
> If you want to create a new directory for your GEM code, use "mkdir" to create a new directory, e.g. 'mkdir ~/MyGEMclone'

6. Now return to your browser and [follow these instructions](https://help.github.com/articles/cloning-a-repository/).

7. GEM is now cloned to your computer! If you want to update your GEM code in the future (because we have added new features), navigate to your GEM directory in Terminal or Bash and type: git pull. 

8. (for internal use or invited collaborators) If you are collaborating on aspects of the GEM code, please create your own branch and make all changes there. Here are some [basic instructions](https://github.com/Kunena/Kunena-Forum/wiki/Create-a-new-branch-with-git-and-manage-branches) and here are some more [detailed instructions and examples](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging).



### Potentially useful resources:

#### Git reference guides:

- [Reference list from git](https://git-scm.com/doc/ext)

- [Git commands guide](http://gitref.org/branching/#branch)

- [Git structure and visual guide](http://rogerdudler.github.io/git-guide/)

- [Git branching](http://gitref.org/branching/#branch)

- [Git workflow](https://www.atlassian.com/git/tutorials/comparing-workflows)

#### Command Line reference guides:

- [Mac Terminal commands](https://ss64.com/osx/)

- [Windows Bash: installation and reference](https://msdn.microsoft.com/en-us/commandline/wsl/about)
