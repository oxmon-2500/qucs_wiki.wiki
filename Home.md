### workflow concise

<span class="someclass">someclass</span>
|Action | Description |
|--- |--- |
|https://github.com/Qucs/qucs| log into your GitHub account and browse to the Qucs repository |
|![fork](https://github.com/oxmon-2500/qucs_wiki/wiki/images/fork2.png) | press the Fork button to create your fork|
|<span class='shelf'>open terminal</span> | |
|```bash
git clone https://github.com/YOURID/qucs qucsMyFeature
```|clone your fork on your computer|
|```cd qucsMyFeature```| change into just created directory|
|```git remote -v```|origin ...github.com/**YOURID**/qucs (fetch)<br>origin ...github.com/**YOURID**/qucs (push)|
|```git remote add upstream https://github.com/Qucs/qucs.git```| |
|```git remote -v```| origin ...github.com/**YOURID**/qucs (fetch)<br>origin ...github.com/**YOURID**/qucs (push)<br>upstream ...github.com/**Qucs**/qucs (fetch)<br>upstream ...github.com/**Qucs**/qucs (push)|
|```git checkout -b myFeatureBranch```|Create a new branch for your changes|
|```git branch```|&nbsp;&nbsp;develop<br>* myFeatureBranch|
|```./configure --prefix=~/local/qucs --disable-doc<br>```make```<br>make install| compile sources|
| |Make changes on your local files, add or remove files. |
|```git diff```| |
|```git status```|see which files have been changed|
|```git pull upstream/develop```| get the latest updates from develop|
|```git add .```| |
|```git commit -m 'comment'```| |
|```git push -u origin myFeatureBranch```| first time, later only ```git push``` |
|```git status```|# On branch myFeatureBranch<br>nothing to commit, working directory clean |
| | |
| | |
| | |
