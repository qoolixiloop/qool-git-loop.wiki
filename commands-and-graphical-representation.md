<h1 align="center"> qool-git-loop.wiki </h1>
<h2 align="center"> 'GIT' Version-Control-System Commands visualized </h2>
coming soon


### 💖 Welcome Dear Friend!  
> You are visiting the qoolixiloop **Git Wiki**. Please read on, if you like to find out, how you can profit from it.  
> Enjoy!  
> :sparkles:


### ⏳ TL;DR 
> Git is a tremendously useful version control system, that can be used for any kind of documents not just for software related projects. But unlike all the other version control systems, it does things differently on a conceptual level and it has its very own terminology. 
> The next section visualizes the main concepts and discusses those commands, which are used during the day in a normal workflow. Git can more, much more, but the content below covers about 99% of what is normally used. 


### 📸 Screenshots and Discussions of the most important Commands and Concepts
> Please click the buttons below to see four screenshots, which show a visualization of the most frequent Git commands.  
>
> <details>
> <summary> 📖  open the screenshots and discussions </summary>
> 📸  
>
> #### Terminology and the Basic Workflow
>
> <details>
> <summary> 📖  click to read about terminology and basic workflow </summary>
> 📸  
>
>
> The image below is my own creation and shows the normal workflow within the most recent snapshot or commit as well as the fact, that the next commit can either come from a local or from a remote repository. Furthermore, it sheds some light on what is meant by **working directory** and **staging area** as well as by **tracked- and untracked files**.  
> Some of those commands can be applied to only one file by adding the file name or to all of them. `$ git add filename`, e.g. applies the command to only one file and `$ git all .` applies the command to all files.  
> Certain commands also change their meaning drastically, when certain options are added. `$ git reset --hard`, e.g. sets all files to unmodified, which means, the state of the last snapshot is restored and all modifications are lost forever. And `$ git checkout -- filename`, e.g. sets the file from modified to unmodified, which means that the recent work on this file is lost.  
> Whenever the work done on a project should be saved in that state for ever, the command `$ git commit -m "my commit message"` is used to create a snapshot. This command takes all the content of the project, compresses and stores it, and calculates a hash value under which the snapshot can be accessed at any time.
>
> ![git commands visualized][1]
>
> 📸  
> </details>
>
> #### Commit- or Snapshot History and Branches
>
> <details>
> <summary> 📖  click to read about commits and branches </summary>
> 📸  
>
> The next image is taken from the book of the [offical Git webpage][21]. It shows the snapshot- or commit history and the concept of branching and merging. In the following few lines the image is being explained.  
> C1 to C6 represent the snapshots taken with the commit command. Or to be more precise, their 40 digit SHA-1 hash value Git uses to name and identify all its snapshots. The arrows are pointers, as we know them from languages like C, and they point to the memory adress of their ancestor snapshot(s).  
> At snapshot C0, Git was initialized with a `$ git init` command, and then a snapshot C1 was added.  
> After snapshot C2, a new branch was created, either with `$ git branch branchname` or with `$ git checkout -b branchname`. At creation time, a new branch is just a pointer represented by the orange box named iss53 and pointing to snapshot C2.  
Then some modifications on the new branch were made, and because there is some mechanism in place, that stores these modifications separtely from those on the master branch, the snapshot C3 is stored separately from the master branch.  
> After creating the snapshot C3, the branch was switched again with `$ git checkout master`, some modifications were made in the master branch, and the snapshot C4 was added.  
> After creating snapshot C4, the branch was swiched once again with `$ git checkout iss53` and after some more modifications in the iss53 branch were made, the snapshot C5 was added.  
> At this point a merge took place, which is a snapshot with two ancestors. As can be seen, the snapshot C6 points back to C4 and C5. Most of the time that works fine, but sometimes, there are merge conflicts, when two separate changes were made in the same file and the same line, after the split of the two branches at snapshot C2 took place. In those cases Git does not try to make a guess to solve this merge conflict, but asks a human to decide, which version should be taken and stored into snapshot C6.  
> Two other points are useful to know: First, because a branch is usually not much more than a file with a 40 digit number, it can be deleted with `$ branch -d branchname` or not, it does not really matter. Second, whenever one tries to change a branch, the current work must either be commited or stashed within the current branch. Otherwise Git will either complain or in rare cases, take some changes into the new branch. The command `$ git stash` is like a reset of the current branch, but one that can be undone, because it creates some kind of personal private snapshot and is used to switch branches, whenever work is not yet ready to be commited.  
>
> ![git history of snapshots and branches][2]
>
> 📸  
> </details>
>
> #### Access old Files or Snapshots.
>
> <details>
> <summary> 📖  click to read about accessing old files or snapshots </summary>
> 📸  
>
> The next image was taken from [here][22]. It shows and discusses the same concepts in more detail. In case one wants to go back in history and access an old snapshot `$ git checkout C1` is the command needed and for an old file from an old snapshot `$ git checkout C1 filename` works fine. C1 and C2 are just placeholders: either the first few digits of the 40 digit hash value must be used or `HEAD`, `HEAD^`, `HEAD^^`, etc., with HEAD meaning the last commit and HEAD^ the commit before last, etc.  
> Heads like branches are just pointers. With HEAD pointing to the last snapshot that is currently loaded and which is used to be working on. This can be any snapshot in the commit history, even though it's usually the last snapshot one wants to carry on with modifications.
>
>
> ![git history of snapshots and branches in detail][3]
>
> 📸  
> </details>
>
> #### Comparing current Work with old States
>
> <details>
> <summary> 📖  click to read about comparing current work with old states </summary>
> 📸  
>
> The image below is from the same source [here][22]. It shows, how to compare different versions with the Git diff command. This command is very useful, and used whenever the information given with `git status` or `git log` is not detailled enough. E.g. `$ git diff HEAD` shows all the not yet commited or staged changes for all files line by line and `$ git diff --cached HEAD` shows all the not yet commited but already staged changes line by line. In order to see the differences between the current local work and the last remote commit, two commands are necessary. First `$ git fetch origin/master` and then `$ git diff master origin/master`, with local branch master and remote branch origin/master. And to compare local work with the last pull from the remote repository, which may contain several snapshots, the commands `$ git diff HEAD@{1}` or `$ git diff HEAD@{1} filename` can be used.  
>
> * ![git diff to see changes][4]
>
> 📸  
> </details>
>
> Before switching to your search engine for answers to your questions you might want to check first the online help with `$ git command --help`.  
> That's it! That covered in a nutshell, what is needed in a normal workflow.  
>
> 📸
>
> </details>


### 🌎 Links
> Please click the button below if you would like to navigate to other pages of
this repository.
> <details>
> <summary> 📖 click me to see the links </summary>
> 🌎 
>
> [Git Code: Gitignore Template to download][701]  
> [Git Wiki: Home][702]  
> [Git Wiki: Gitignore Template][703]  
>
> 🌎 
> </details>


### 💻 About me
> My name is Roland Benz, I live in Zurich, Switzerland and decided spontaneously to dedicate my time and knowledge to some projects on GitHub. By clicking the button below you will get all the necessary information with respect to hiring and donations.
>
> <details>
> <summary> 📖 please click me ... </summary>
>
> :dizzy:
>
> ##### Hiring and Collaboration
> There is a [personal repository][602] dedicated to hiring and collaboration. If you are located in Switzerland this is the place, where you can find some sort of CV and contact information.
>
> ##### Donations 
> The qoolixiloop repositories will constantly be filled with great content. This service to the general public comes as a huge effort from my side. In case you are a wealthy person or an executive of a big organization, not knowing, where to invest all the money that is pouring in, there is hope on the horizon. Below you will find my lonely and empty bank account, grateful and happy about any kind of attention. 
>
> :dizzy:
>
> <details>
> <summary> 📖 show details for a bank transfer </summary>
>
> :dizzy:
>
> Details for a bank transfer to my account   
> Informations pour un virement bancaire sur mon compte   
> Detalles para una transferencia bancaria a mi cuenta   
> Angaben für eine Überweisungen auf mein Konto   
>
> | :dizzy:                  | Details / Information / Detalles / Angaben  
> | :--------------------------- | :--------------------------------------- |   
> BIC (SWIFT-Code) of my bank | POFICHBEXXX   
> BIC (SWIFT-Code) de ma banque | POFICHBEXXX   
> BIC (SWIFT-Code) de mi banco | POFICHBEXXX 
> BIC (SWIFT-Code) meiner Bank |	POFICHBEXXX   
> :dizzy: | :dizzy: |
> Name/Adresse of my bank |  PostFinance AG, Mingerstrasse 20, 3030 Bern, Switzerland   
> Nom et adresse de ma banque | PostFinance AG, Mingerstrasse 20, 3030 Bern, Suisse   
> Nombre y dirección de mi banco | PostFinance AG, Mingerstrasse 20, 3030 Bern, Suiza  
> Name/Adresse meiner Bank |  PostFinance AG, Mingerstrasse 20, 3030 Bern, Schweiz   
> :dizzy: | :dizzy: |
> My account number (IBAN)   |  CH08 0900 0000 8007 4635 1   
> Mon numéro de compte |  CH08 0900 0000 8007 4635 1   
> Mi número de cuenta |  CH08 9000 0000 8007 4635 1   
> Meine Kontonummer (IBAN)   |  CH08 0900 0000 8007 4635 1   
> :dizzy: | :dizzy: |
> My name and address | Roland Benz, Felsber 2, 8052 Zurich, Switzerland   
> Mon nom et adresse  | Roland Benz, Felsber 2, 8052 Zurich, Suisse   
> Mi nombre y dirección | Roland Benz, Felsberg 2, 8052 Zurich, Suiza   
> Mein Name und Adresse  | Roland Benz, Felsberg 2, 8052 Zürich, Schweiz	 
>
> :dizzy:
> </details>
>
> </details>

<p align="center">
<a href="https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=ZJSNJNBGL8MVE&source=url" target="_blank">
  <img src="https://www.paypalobjects.com/en_US/CH/i/btn/btn_donateCC_LG.gif"/>
</a>  
</p>

------------------------
qoolixiloop, 23. Nov. 2018  




[//]: # (links only needed for 'qool-tmux-loop.wiki')

[1]: pictures/git_commands_visualized_1.png
[2]: pictures/git_history_of_snapshots_and_branches.png
[3]: pictures/git_history_of_snapshots_and_branches_detailed.png
[4]: pictures/git_diff.png
[20]: https://carbon.now.sh
[21]: https://git-scm.com/book/en/v2
[22]: https://https://my.oschina.net/donngchao/blog/539567


[//]: # (github.com links of 'Code: README.md' and 'Wiki: Home.md')

[101]: https://github.com/qoolixiloop/qool-helloworld-loop "qool-helloworld-loop"
[102]: https://github.com/qoolixiloop/qool-helloworld-loop/wiki "qool-helloworld-loop.wiki"
[201]: https://github.com/qoolixiloop/qool-angular2-loop "qool-angular2-loop"
[202]: https://github.com/qoolixiloop/qool-angular2-loop/wiki "qool-angular2-loop.wiki"
[301]: https://github.com/qoolixiloop/qool-awk-loop "qool-awk-loop"
[302]: https://github.com/qoolixiloop/qool-awk-loop/wiki "wikiqool-awk-loop.wiki"
[401]: https://github.com/qoolixiloop/qool-bash-loop "qool-bash-loop"
[402]: https://github.com/qoolixiloop/qool-bash-loop/wiki "wikiqool-bash-loop.wiki"
[501]: https://github.com/qoolixiloop/qool-c-loop "qool-c-loop"
[502]: https://github.com/qoolixiloop/qool-c-loop/wiki "qool-c-loop/wiki"
[601]: https://github.com/qoolixiloop/qool-cv-loop "qool-cv-loop"
[602]: https://github.com/qoolixiloop/qool-cv-loop/wiki "qool-cv-loop/wiki"
[701]: https://github.com/qoolixiloop/qool-git-loop "qool-git-loop"
[702]: https://github.com/qoolixiloop/qool-git-loop/wiki "qool-git-loop/wiki"
[801]: https://github.com/qoolixiloop/qool-java-loop "qool-java-loop"
[802]: https://github.com/qoolixiloop/qool-java-loop/wiki "qool-java-loop/wiki"
[901]: https://github.com/qoolixiloop/qool-linux-loop "qool-linux-loop"
[902]: https://github.com/qoolixiloop/qool-linux-loop/wiki "qool-linux-loop/wiki"
[1001]: https://github.com/qoolixiloop/qool-markdown-loop "qool-markdown-loop"
[1002]: https://github.com/qoolixiloop/qool-markdown-loop/wiki "qool-markdown-loop/wiki"
[1101]: https://github.com/qoolixiloop/qool-python-loop "qool-python-loop"
[1102]: https://github.com/qoolixiloop/qool-python-loop/wiki "qool-python-loop/wiki"
[1201]: https://github.com/qoolixiloop/qool-springboot-loop "qool-springboot-loop"
[1202]: https://github.com/qoolixiloop/qool-springboot-loop/wiki "qool-springboot-loop/wiki"
[1301]: https://github.com/qoolixiloop/qool-tmux-loop "qool-tmux-loop"
[1302]: https://github.com/qoolixiloop/qool-tmux-loop/wiki "qool-tmux-loop/wiki"
[1401]: https://github.com/qoolixiloop/qool-vim-loop "qool-vim-loop"
[1402]: https://github.com/qoolixiloop/qool-vim-loop/wiki "qool-vim-loop/wiki"
[1501]: https://github.com/qoolixiloop/qool-.vimrc-loop "qool-.vimrc-loop"
[1502]: https://github.com/qoolixiloop/qool-.vimrc-loop/wiki "qool-.vimrc-loop/wiki"


[//]: # (github.com links of all other 'Wiki: pages.md')

[303]: https://github.com/qoolixiloop/qool-awk-loop/wiki/awk-cheet-sheet
[304]: https://github.com/qoolixiloop/qool-awk-loop/wiki/bash-script-with-awk-to-learn-from-example
[403]: https://github.com/qoolixiloop/qool-bash-loop/wiki/bash-script-to-learn-from-example
[404]: https://github.com/qoolixiloop/qool-bash-loop/wiki/bash-script-template
[405]: https://github.com/qoolixiloop/qool-bash-loop/wiki/bash-scripting-cheetsheet
[406]: https://github.com/qoolixiloop/qool-bash-loop/wiki/bash-scripting-reference-cards
[703]: https://github.com/qoolixiloop/qool-git-loop/wiki/a-.gitignore-template
[704]: https://github.com/qoolixiloop/qool-git-loop/wiki/commands-and-graphical-representation
[903]: https://github.com/qoolixiloop/qool-linux-loop/wiki/sed-in-a-nutshell
[904]: https://github.com/qoolixiloop/qool-linux-loop/wiki/bash-script-with-sed-to-learn-from-example
[905]: https://github.com/qoolixiloop/qool-linux-loop/wiki/grep-in-a-nutshell
[906]: https://github.com/qoolixiloop/qool-linux-loop/wiki/bash-script-with-grep-to-learn-from-example
[907]: https://github.com/qoolixiloop/qool-linux-loop/wiki/cut-in-a-nutshell
[1003]: https://github.com/qoolixiloop/qool-markdown-loop/wiki/browser-navigation-with-grip-running
[1004]: https://github.com/qoolixiloop/qool-markdown-loop/wiki/add-paypal-button
[1005]: https://github.com/qoolixiloop/qool-markdown-loop/wiki/add-images
[1303]: https://github.com/qoolixiloop/qool-tmux-loop/wiki/pair-programming-with-tmate
[1304]: https://github.com/qoolixiloop/qool-tmux-loop/wiki/tmux-cheet-sheet
[1305]: https://github.com/qoolixiloop/qool-tmux-loop/wiki/tmux-start-up-script
[1503]: https://github.com/qoolixiloop/qool-.vimrc-loop/wiki/My-.vimrc-configruation-file-explained-in-detail


