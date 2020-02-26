### workflow concise

<span class="class_01">##initialization</span><!-- comment222 -->
|Action | Description |
|--- |--- |
| ------open browser------ | |
|`https://github.com/YOURID/`<br>`https://github.com/Qucs/qucs`| log into your GitHub account and browse to the Qucs repository |
|![fork](https://github.com/oxmon-2500/qucs_wiki/wiki/images/fork2.png) | press the Fork button to create your fork|
|<span id='id_01'>------open terminal------</span> | |
|```git clone https://github.com/YOURID/qucs qucsMyFeature```|clone your fork on your computer|
|```cd qucsMyFeature```| change into just created directory|
|```git remote -v```|origin ...github.com/**YOURID**/qucs (fetch)<br>origin ...github.com/**YOURID**/qucs (push)|
|```git remote add upstream https://github.com/Qucs/qucs.git```| |
|```git remote -v```| origin ...github.com/**YOURID**/qucs (fetch)<br>origin ...github.com/**YOURID**/qucs (push)<br>upstream ...github.com/**Qucs**/qucs (fetch)<br>upstream ...github.com/**Qucs**/qucs (push)|
|```git push --set-origin origin```| every next pull and pop with no need for specify origin|
|```git checkout -b myFeatureBranch```|create a new branch for your changes|
|```git branch```|&nbsp;&nbsp;develop<br>* myFeatureBranch|
|```./configure --prefix=~/local/qucs --disable-doc && make && make install```| compile sources|

<!--https://stackoverflow.com/questions/21756614/difference-between-git-merge-origin-master-and-git-pull-->
<span class="class_01">### making changes{#custom-id}</span>
|Action | Description |
|--- |--- |
|```myEditor && git diff --color```|Make changes on your local files, add or remove files and show differences |
|```git status```|see which files have been changed|
|```git pull origin develop```| get the latest updates from remote develop<br>= git fetch -p && git merge|
|```git add .```| |
|```git commit -m 'comment'```| |
|```git push -u origin myFeatureBranch```| first time, later only ```git push``` |
|```git status```|# On branch myFeatureBranch<br>nothing to commit, working directory clean |

<!--https://github.com/edx/edx-platform/wiki/How-to-Rebase-a-Pull-Request-->
<span class="class_01">### making Pull Request {#custom-id}</span>
|Action | Description |
|--- |--- |
| ```git rebase -i ${git merge-base my-branch edx/master}```| |
| | |
| | |

 **[xxx](https://github.com/oxmon-2500/qucs_wiki/wiki/qucs/p.html)**

 **[xxx](https://github.com/oxmon-2500/qucs_wiki/wiki/qucs/PushRequest.md)**
