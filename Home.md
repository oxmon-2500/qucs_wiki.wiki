## git workflow step by step <!--https://www.markdownguide.org/extended-syntax-->

### Initialization<!-- comment222 -->
|Action | Description |
|---    |---          |
|**open browser**&nbsp;&nbsp;  |![browser](images/browsers.png) |
|`https://github.com/YOURID/`<br>`https://github.com/Qucs/qucs`| log into your GitHub account<br>browse to the Qucs repository |
|![fork](images/fork.png) | press the Fork button to create your fork|
|**open terminal**&nbsp;&nbsp;  |![terminal](images/terminal.png) |
|```git clone https://github.com/YOURID/qucs```|clone your fork on your computer|
|```cd qucs```| change into just created directory|
|```git remote -v```|origin ...github.com/**YOURID**/qucs       |
|```git remote add upstream https://github.com/Qucs/qucs.git```|define upstream|
|```git remote -v```| origin ...github.com/**YOURID**/qucs<br>upstream ...github.com/**Qucs**/qucs|
|```git checkout develop```|contains the latest developments or unstable|
|```git checkout -b myFeatureBranch```|create a new branch for your changes|
|```git push --set-upstream origin myFeatureBranch```| every next pull and pop with no need for specify origin|
|```git branch```|&nbsp;&nbsp;develop<br>&nbsp;&nbsp;master<br>* myFeatureBranch|
|```./bootstrap```<br>```./configure --prefix=~/local/qucs --disable-doc && make [-j8] && make install```| compile sources<br>CXXFLAGS=-g3 ./configure ... for debug flag|

<!--https://stackoverflow.com/questions/21756614/difference-between-git-merge-origin-master-and-git-pull-->
### Make changes
|Action | Description |
|--- |--- |
|**merge upstream/develop**||
|```git fetch upstream```|Fetch the branches and their respective commits<br>from the upstream repository|
|```git checkout develop```| Check out your fork's local develop branch. |
|```git merge upstream/develop```|Merge the changes from upstream/develop into<br>your local develop branch|
|```git push -u origin develop```|bring up to date origin/develop|
|```git checkout myfeatureBranch```|change to myfeatureBranch|
|```git merge origin/develop```|Merge the changes from origin/develop into<br>your local branch|
|**Make changes** ||
|```myEditor && git diff --color```|Make changes on your local files,<br>add or remove files and show differences |
|```git status```|see which files have been changed|
|```git pull origin develop```| get the latest updates from remote develop<br>= git fetch -p && git merge|
|```git add --all .```| or add only some files |
|```git commit -m 'comment'```|this comment will be shown while rebasing |
|```git push -u origin myFeatureBranch```| first time, later only ```git push``` |
|```git status```|# On branch **myFeatureBranch**<br>nothing to commit, working directory clean |

<!--https://github.com/edx/edx-platform/wiki/How-to-Rebase-a-Pull-Request-->
### Publish your changes
|Action | Description |
|--- |--- |
|```git log --oneline --pretty="%h %ci %<(20,trunc) %an %s" -n 30```|show your commits|<!--|```Br=$(git rev-parse --abbrev-ref HEAD)```|current branch name||```git show-branch $(git merge-base $Br develop) HEAD```|show last commits|-->
|```git checkout develop```||
|```git pull origin develop```|origin is the project remote|
|```git checkout myFeatureBranch```||
|```git rebase develop```|put myFeatureBranch on top of develop|
|```git checkout -b myFeatureBranch-cleanup```|new branch for cleanup operation|
|```git rebase -i develop```|iterative rebase cleanup the mess, keep original branch just in case|
|```git push -f origin myFeatureBranch-cleanup:myFeatureBranch```|overwrite branch on existing PR|
|in case develop was not updated||
|```git rebase -i xxxxxx```| use last hash before the first commit (latest by date) in the feature branch. Resetting:<br>```git reset --hard origin/myFeatureBranch```|
|```git diff myFeatureBranch origin/myFeatureBranch```|see changes|
|```git push --force```|force-push to update pull request|
|**open browser**&nbsp;&nbsp;  |![browser](images/browsers.png) |

<!--https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/syncing-a-fork-->
### Syncing the fork
|Action | Description |
|--- |--- |
|**syncing develop**||
|```git remote -v```|origin ...github.com/**YOURID**/qucs...<br>upstream ...github.com/**Qucs**/qucs...|
|```git fetch -p upstream```|Fetch the branches and their respective commits<br>from the upstream repository|
|```git stash -u```| store project unrelated files |
|```git checkout develop```| Check out your fork's local develop branch. |
|```git merge upstream/develop```or<br>```git rebase upstream/develop```|Merge the changes from upstream/develop into<br>your local develop branch|
|```git push -u origin develop```|update origin/develop|
|**syncing master after a release**||
|```git fetch -p upstream```|Fetch the branches and their respective commits<br>from the upstream repository|
|```git checkout master```| Check out your fork's local master branch. |
|```git merge upstream/master```or<br>```git rebase upstream/master```|Merge the changes from upstream/master into<br>your local master branch|
|```git push -u origin master```|update origin/master|
|```git stash pop```| restore your files |

### GIT
|Action | Description |
|--- |--- |
|```git push origin :myFeatureBranch```|delete remote branch|
|```git branch -d myFeatureBranch```|delete local|
|```git commit --amend```<br>```git push -f```|changing last commit message|
|```git diff --name-only HEAD..origin/develop```|show files changed|
|```git rebase --abort```| undo last rebase |
