<h1 align="center"> qool-git-loop.wiki </h1>
<h2 align="center"> 'GIT' Version-Control-System Commands visualized </h2>
coming soon


### 💖 Welcome Dear Friend!  
> You are visiting the qoolixiloop **Git Wiki**. Please read on, if you like to find out, how you can profit from it.  
> Enjoy!  
> :sparkles:


### 📸 Screenshots
> Please click the button below to see the screenshot, showing a visualization of the most frequent git commands.  
>
> <details>
> <summary> 📖  open the screenshot </summary>
> 📸  
> The picture is my own creation and shows the normal workflow within the most recent snapshot or commit. It shows what is meant by working directory and staging area as well as by tracked and untracked files.  
> Some of those commands can be applied to only one file by adding the file name or to all of them. `$ git add .`, e.g. applies the command to all files.  
> Certain commands change their meaning drastically when certain option are added. `$ git reset --hard`, e.g. sets all your files to unmodified, which means all your modifications are lost forever. `$ git checkout -- filename`, e.g. sets your file from modified to unmodified, which means that you loose recent your work on this file.  
>
> * ![git commands visualized][1]
>
> The next picture is taken from [here][21]. It shows the snapshot- or commit history and the concept of branching and merging. C1 to C6 represent the snapshots taken with the commit command. Or to be more precise, their 40 digit hash value Git uses to name and identify all its snapshots.The arrows are pointers, as we know them from languages like C, so they point to their ancestor snapshot(s) into the past.  
> At snapshot C0 all began with a `$ git init`.  
> After snapshot C2, a new branch was made with either `$ git branch branchname` or with `$ git checkout -b branchname`. At creation time, the new branch is just a pointer represented by the orange box named iss53 and pointing to snapshot C2. After that, some modification on the repository took place, and because there is some mechanism in place, that stores these modifications separtly from those on the master branch, the snapshot C3 is stored separately from master branch.  
> After taking the snapshot C3, the branch was changed again with `$ git checkout master`, some modifications made in the master branch, and the snapshot C4 taken. 
> After taking snapshot C4, once again the branch was changed and after some more modifications in the iss53 branch the snapshot C5 was taken.  
> At this point a merge took place, which is a snapshot with two ancestors. As you can see, snapshot C6 point back to C4 and C5. Most of the time that works fine, but sometimes there are merge conflicts, when there are two separate changes made in the same file and the same line, since the two branches split at snapshot C3. Then git askes you to solve this merge conflict and decide which version you would like to take into snapshot C6.  
> Two other points are importan: First, since a branch is only a file with a 40 digit number, you can leave it or delete it with `$ branch -d branchname`. Second, whenever you change a branch you will either have to commit your current work in the old branch, or you can stash it.  
>
> * ![git history of snapshots and branches][2]
>
>
> The next image was taken from [here][23]. It shows and discusses the same concepts in more detail.  
> In case I want to go back in history and access an old snapshots `$ git checkout C1` or an old file from an old snapshot `$ git checkout C1 filename` works fine. Instead of C1 or C2 the first few numbers of the 40 digit hash value (SHA 1) can be used or HEAD, HEAD^, HEAD^^ with HEAD meaning last commit and HEAD^ the commit before last.  
>
> * ![git history of snapshots and branches in detail][3]
>
> The image below is from the same source. It shows how to compare different versions with diff command. I very often use `$ git diff HEAD` which shows me the not yet commited or staged changes and `$ git diff --cached HEAD` to show the not yet commited but already staged changes in the whole repository. In order to see the differences between my current local work and the last remote commit, two commands are necessary. First `$ git fetch origin` and then `$ git diff master origin/master`. With local branch master and remote branch origin/master. And to compaire my work with the last pull from remote GitHub, which may contain several commits the commands `$ git diff HEAD@{1}` or `$ git diff HEAD@{1} filename` work fine.  
>
> * ![git diff to see changes][4]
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


