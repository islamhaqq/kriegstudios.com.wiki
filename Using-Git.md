# What is Git?
> "_By far, the most widely used modern version control system in the world today is Git. Git is a mature, actively maintained open source project originally developed in 2005 by Linus Torvalds, the famous creator of the Linux operating system kernel. A staggering number of software projects rely on Git for version control, including commercial projects as well as open source. Developers who have worked with Git are well represented in the pool of available software development talent and it works well on a wide range of operating systems and IDEs (Integrated Development Environments)._" — Atlassian

Long story short, Git makes the lives of developers easier by making collaborating with a large team easier. It's industry standard, so learning it is essential. Krieg Studios will be using Git for everything: the website, the gameplay programming, the maps, even the art assets (maybe), UE4, pretty much the whole game project.

## Learning About Git
Everything about Git is on their [documentations](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=0ahUKEwibueC_54nOAhUKJh4KHRD3DvgQFgghMAA&url=https%3A%2F%2Fgit-scm.com%2Fdocumentation&usg=AFQjCNGgHEIrx5ZOhLUJg4kDIGuWr4MTRg&sig2=PP2xNip6sGmfzOwwZS_rzQ) in the main site. Don't depend on this wiki; this wiki is just to point you in the right direction and give you quick answers. Most certainly, every question you have about Git is already asked in the internet and addressed.


## How Does Git Work?
Check out the [Git basics on their website](https://git-scm.com/book/en/v2/Getting-Started-Git-Basics). This tells you how Git works. 

### Tree Analogy
It's a tree. There's one main branch, usually called Master. Let's call Master a trunk for the analogy's purpose. Then there are other branches that branch out from Master. Shit going in random directions, who knows. Some break, some are successful, some contribute to the tree, some are failures. Some branches are coming out of other branches. Some branches break off from the whole tree and make a tree for itself.

Master is the main code, generally. And the branches are work in progress stuff. You, as a fellow Krieg Studios member, will be making tons of branches. Each branch would correspond to the problem you are solving. For example, if you want to make the first level, you can call the new branch FirstLevel. Let's say you absolutely screw up the first level and this crashes the entire game. Well not to worry! You have a branch, so if a branch breaks off a tree, it's not a big deal. Is this starting to make sense?

Branches are a risk-free way of breaking, testing, and innovating the main code. This is where _Pull Requests_ and _Merging_ come into play. Every time you are done with your branch and you think it is worthy of being added to the official code, then you create a pull request: requesting Master to merge your branch into Master. The branch becomes one with the master, and now you can delete your branch.

But what if someone pull requests a broken branch and then it gets merged? Uh oh. Nah, not a big deal. Just delete the commit. A commit by the way means a change someone made. Git is a version/source control system; this means it keeps track of the history of changes and you can alter that history however way you want.

Git is non-centralized, which means there's no central server hosting all the files. That's what makes it so cool. It's like a little digital purse that keeps an **ENTIRE** project's worth of code in it. And then you can take this little purse around with you everywhere and give it to people, and it'll keep track of everyone's changes. Everything is compressed in a tiny .git file, its marvelous. You want to move repository to a different folder? Go ahead, just move the .git folder elsewhere and type ```$ git pull.``` Watch as all the files appear from thin air.

Git is easy to learn but damn hard to use if you don't know how it works. You **WILL** screw something up if you don't have a good understanding of how it works. If you need help, all the questions you're asking are already answered on the internet such as on StackOverflow. If you need further clarification, feel free to ask your teammates.

## Git Hosting Services
In order to use Git as a team, we obviously need some kind of network like the internet or a LAN. This is where hosting services come into play. Git is obviously really popular, so there are bound to be lots of hosting services. But there are a few very popular ones.

### GitHub
> "_GitHub is a Git repository hosting service, but it adds many of its own features. While Git is a command line tool, GitHub provides a Web-based graphical interface. It also provides access control and several collaboration features, such as a wikis and basic task management tools for every project._" — GitHub

GitHub is the most popular Git repository hosting service out there. There's a gigantic community there. Krieg Studios ideally intends to only use GitHub but GitLab offers a better free package (more LFS, Large File Storage). Currently the website is being worked on and hosted in GitHub right [here](https://github.com/KriegStudios/KriegStudios).

### GitLab
Its almost the same thing as GitHub, just a little different. The community is smaller, but they offer 10GB worth of LFS unlike GitHub's 1GB.

# Using Git

## Downloading Git
You may look at the repositories online, but you can't actually use it. In order to actually use the Git repository you now have access to, you need to download Git. 

1. Download Git on Git's [main website](https://git-scm.com/downloads). Download the latest version and make sure its for the right operating system.
2. Make sure to download Git Bash along with the command line
3. On Windows, when the Installer asks if you want to download to all users, make sure to check that box; this will install Git in Program Files instead of Users.
4. When it asks to add to PATH, also check the box. This will allow the ```$git``` command to be used on terminals.

On Windows, Git Bash, Git CMD, and Git GUI should now be downloaded! Git Bash is all you need. Unfortunately Git Bash may seem a bit intimidated and scary, especially if you're not much of a programmer. But don't worry, its actually very easy to use.

## Using Git Bash
Okay. So take a deep breath.

Git Bash is basically a Unix terminal. Unix is an ancient operating system that Linux and Mac is based off of. This terminal is found in Linux and Mac computers. So these commands will seem foreign to many of you. 

Note: Git is _**NOT**_ the same thing as the Unix Terminal. The Unix Terminal just lets you use Git. Git is like any other program, except you need to use the Unix Terminal to use it properly.

### Useful Commands
Now. Since this is a Unix terminal we're dealing with, there are tons of commands. A lot of these commands are Unix commands, and a lot of them are Git commands. 

Note: ```$``` means its a command line, not code. ```$``` means something you type into the terminal.

Git commands look like this.
```
$ git blah blah blah blah
$ git clone blah blah blah
$ git init
$ git checkout blah blah
$ git commit blah blah
```

Unix commands look like this:
```
$ cd blah blah
$ ls
$ mkdir blah blah
```

```
$ // this means its a command line
$ cd // this is a Unix command since "git" isn't proceeding it
$ git clone // this is a Git command since "git" is proceeding it
```

Notice the difference?

#### Basic Unix Commands
```
$ cd /c/users/syedn/documents/'unreal projects' // cd changes directory throughout your computer
$ mkdir KriegStudiosGitRepo // mkdir makes a new folder
$ cd KriegStudiosGitRepo // this changes the directory to the specified folder
```

### Basic Git Commands
```
$ git clone git@gitlab.com:SyedAman/ks-vr-game.git // this clones the UE4 project onto your local computer
$ git checkout -b NewBranch // this makes a new branch with -b called NewBranch and then switches to it using checkout
```

## Configuring Git
### Email and Name
Read [how to set up Git](https://help.github.com/articles/set-up-git/). This will show you how to configure Git with your email and your name (not your username). Make sure this email corresponds with the email you will use signing up to GitHub or GitLab.

```
$ git config --global user.name "YOUR NAME"
$ git config --global user.email "YOUR EMAIL ADDRESS"
```

### Caching your Credentials
We use HTTPS secured repositories. This requires you to [cache your credentials in Git](https://help.github.com/articles/caching-your-github-password-in-git/):

```
$ git config --global credential.helper wincred
```

# Getting Started Working on the Game
Yeah yeah, you know how Git works and you want to get started working on the game. So how do you do it?

## First Visit the KS Repositories Online
This is where all the magic is located. You can see the history of the whole Krieg Studios game project. You can see everything here. Basically, this is the online representation of our project, without it downloaded locally in your computer. So you can't actually start working just yet, but you _CAN_ see the GitHub repo but not the GitLab repo! 

Note you won't even have read access to the GitLab repo because it's private unless you're added as a collaborator. The GitHub repo is public and therefore you can see it without being added as a collaborator.

Check out the repositories online:
* [Main KS UE4 Project On GitLab](https://gitlab.com/SyedAman/ks-vr-game)
* [KS Website and Wiki On GitHub which you're kinda looking at right now](https://github.com/KriegStudios/kriegstudios.com)

## Then Gain Access to KS Repositories by Making an Account
Since we are using two Git repo hosting services, GitHub and GitLab, you'll need to make accounts for both. Krieg Studios' repository is privately hosted in GitLab and publically on GitHub. So in order to gain access to them to start collaborating, you need to make an account to get started. Then you need to be added by an admin to the team member/collaborator list.

1. Make an account for GitHub
2. Make an account for GitLab
3. Message Syed and give him your username so you may be added to the repo.
4. On GitHub, you need to accept the invite. The invite may be hard to find, but it's there.
5. On GitLab, you are automatically accepted.

## Clone That Shit
The main repository, the Unreal Engine 4 project, is located in GitLab. So clone the repo in a good place in your computer. Just change directory to wherever you wanna download it and input this command in the Git Bash terminal.

This will most likely ask for login information. Just type in the email and password that you use to login to GitLab.
```
$ git clone https://gitlab.com/SyedAman/ks-vr-game.git
```

Unlike the GitLab link that clones the UE4 project, this clones the kriegstudios.com website. If you want to work on the website, go ahead:
```
$ git clone https://github.com/KriegStudios/kriegstudios.com.git
```

# Finally, Launch the KS UE4 Game Project!
Once you cloned the GitLab repo, you have the copy of the game that everyone else is using. Isn't that cool!? Anyways... now it's to overcome some more technical hurdles, lmao.

## Download Visual Studio Code
In order to build the UE4 project properly you need Visual Studio Community Edition (even if you aren't a programmer or if you will never use Visual Studio) simply because other people will be using it and because you're sharing ONE KS project, not separate ones for programmers and designers.

## Build the UE4 Project
Double click the only .ue4project file in the cloned repo. It will build the UE4 project, hopefully (fingers crossed). Report it if you can't build.