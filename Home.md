### workflow concise

<span class="class_01">##initialization</span><!-- comment222 -->
|Action | Description |
|---    |---          |
|**open browser**&nbsp;&nbsp; ![browser](images/browsers.png) | |
|`https://github.com/YOURID/`<br>`https://github.com/Qucs/qucs`| log into your GitHub account<br>and browse to the Qucs repository |
|![fork](images/fork.png) | press the Fork button to create your fork|
|**open terminal**&nbsp;&nbsp; ![terminal](images/terminal.png) | |
|```git clone https://github.com/YOURID/qucs qucsMyFeature```|clone your fork on your computer|
|```cd qucsMyFeature```| change into just created directory|
|```git remote -v```|origin ...github.com/**YOURID**/qucs       |
|```git remote add upstream https://github.com/Qucs/qucs.git```| |
|```git remote -v```| origin ...github.com/**YOURID**/qucs<br>upstream ...github.com/**Qucs**/qucs|
|```git push --set-origin origin```| every next pull and pop with no need for specify origin|
|```git checkout -b myFeatureBranch```|create a new branch for your changes|
|```git branch```|&nbsp;&nbsp;develop<br>* myFeatureBranch|
|```./configure --prefix=~/local/qucs --disable-doc && make && make install```| compile sources|

<!--https://stackoverflow.com/questions/21756614/difference-between-git-merge-origin-master-and-git-pull-->
<span class="class_01">### making changes{#custom-id}</span>
|Action | Description |
|--- |--- |
|```myEditor && git diff --color```|Make changes on your local files,<br>add or remove files and show differences |
|```git status```|see which files have been changed|
|```git pull origin develop```| get the latest updates from remote develop<br>= git fetch -p && git merge|
|```git add .```| |
|```git commit -m 'comment'```| |
|```git push -u origin myFeatureBranch```| first time, later only ```git push``` |
|```git status```|# On branch **myFeatureBranch**<br>nothing to commit, working directory clean |

<!--https://github.com/edx/edx-platform/wiki/How-to-Rebase-a-Pull-Request-->
<span class="class_01">### making Pull Request {#custom-id}</span>
|Action | Description |
|--- |--- |
| ```git rebase -i ${git merge-base my-branch edx/master}```| |

<!--https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/syncing-a-fork-->
### Syncing a fork
|Action | Description |
|--- |--- |
|    |**syncing master after a release**|
|```cd qucsMyFeature```|Change the current working directory to your local project|
|```git status```|   |
|```git remote -v```|origin ...github.com/**YOURID**/qucs...<br>upstream ...github.com/**Qucs**/qucs...|
|```git fetch upstream```|Fetch the branches and their respective commits<br>from the upstream repository|
|```git checkout master```| Check out your fork's local master branch. |
|```git merge upstream/master```|Merge the changes from upstream/master into<br>your local master branch|
|```git push -u origin master```| |
|    |**syncing develop**|
|```git fetch upstream```|Fetch the branches and their respective commits<br>from the upstream repository|
|```git checkout develop```| Check out your fork's local develop branch. |
|```git merge upstream/develop```|Merge the changes from upstream/develop into<br>your local develop branch|
|```git push -u origin develop```| |

