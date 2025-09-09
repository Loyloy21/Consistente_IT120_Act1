
consi@Leonard MINGW64 ~
$ cd documents

consi@Leonard MINGW64 ~/documents
$ mkdir Consistente_IT120_Act1
mkdir: cannot create directory ‘Consistente_IT120_Act1’: File exists

consi@Leonard MINGW64 ~/documents
$ mkdir Consistente_IT120_Act1

consi@Leonard MINGW64 ~/documents
$ cd Consistente_IT120_Act1

consi@Leonard MINGW64 ~/documents/Consistente_IT120_Act1
$ git init
Initialized empty Git repository in C:/Users/consi/Documents/Consistente_IT120_Act1/.git/

consi@Leonard MINGW64 ~/documents/Consistente_IT120_Act1 (master)
$ touch Profile.txt Education.txt Background.txt Readme.txt Test.py

consi@Leonard MINGW64 ~/documents/Consistente_IT120_Act1 (master)
$ git add .

consi@Leonard MINGW64 ~/documents/Consistente_IT120_Act1 (master)
$ git commit -m "Initial commit"
[master (root-commit) 982d29e] Initial commit
 5 files changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 Background.txt
 create mode 100644 Education.txt
 create mode 100644 Profile.txt
 create mode 100644 Readme.txt
 create mode 100644 Test.py

consi@Leonard MINGW64 ~/documents/Consistente_IT120_Act1 (master)
$ git branch Consistente_B1

consi@Leonard MINGW64 ~/documents/Consistente_IT120_Act1 (master)
$  git branch Consistente_B2

consi@Leonard MINGW64 ~/documents/Consistente_IT120_Act1 (master)
$  git branch Consistente_B3

consi@Leonard MINGW64 ~/documents/Consistente_IT120_Act1 (master)
$  git branch Consistente_B4

consi@Leonard MINGW64 ~/documents/Consistente_IT120_Act1 (master)
$

git add. 
git commit -m "initial commit"

consi@Leonard MINGW64 ~/documents/Consistente_IT120_Act1 (master)
$ git checkout Consistente_B1
Switched to branch 'Consistente_B1'

consi@Leonard MINGW64 ~/documents/Consistente_IT120_Act1 (Consistente_B1)
$ git merge master
Updating 982d29e..7a9885f
Fast-forward
 Background.txt |  1 +
 Education.txt  |  4 ++++
 Profile.txt    |  7 +++++++
 Readme.txt     | 51 +++++++++++++++++++++++++++++++++++++++++++++++++++
 4 files changed, 63 insertions(+)

consi@Leonard MINGW64 ~/documents/Consistente_IT120_Act1 (Consistente_B1)
$

git add Profile.txt
git add Readme.txt
git commit -m "New insertion"

consi@Leonard MINGW64 ~/documents/Consistente_IT120_Act1 (Consistente_B1)
$ git checkout Consistente_B2
Switched to branch 'Consistente_B2'

consi@Leonard MINGW64 ~/documents/Consistente_IT120_Act1 (Consistente_B2)
$ git merge master
Updating 982d29e..7a9885f
Fast-forward
 Background.txt |  1 +
 Education.txt  |  4 ++++
 Profile.txt    |  7 +++++++
 Readme.txt     | 51 +++++++++++++++++++++++++++++++++++++++++++++++++++
 4 files changed, 63 insertions(+)

consi@Leonard MINGW64 ~/documents/Consistente_IT120_Act1 (Consistente_B2)
$ git checkout Consistente_B1 -- Readme.txt

consi@Leonard MINGW64 ~/documents/Consistente_IT120_Act1 (Consistente_B2)
$

git add Education.txt
git add Readme.txt
git commit -m "New insertion"

consi@Leonard MINGW64 ~/documents/Consistente_IT120_Act1 (Consistente_B2)
$ git checkout Consistente_B3
Switched to branch 'Consistente_B3'

consi@Leonard MINGW64 ~/documents/Consistente_IT120_Act1 (Consistente_B3)
$ git merge master
Updating 982d29e..7a9885f
Fast-forward
 Background.txt |  1 +
 Education.txt  |  4 ++++
 Profile.txt    |  7 +++++++
 Readme.txt     | 51 +++++++++++++++++++++++++++++++++++++++++++++++++++
 4 files changed, 63 insertions(+)

consi@Leonard MINGW64 ~/documents/Consistente_IT120_Act1 (Consistente_B3)
$ git checkout Consistente_B2 -- Readme.txt

consi@Leonard MINGW64 ~/documents/Consistente_IT120_Act1 (Consistente_B3)
$ git rm Test.py
rm 'Test.py'

git add Background.txt
git add Readme.txt
git commit -m "New insertion"

consi@Leonard MINGW64 ~/documents/Consistente_IT120_Act1 (Consistente_B3)
$ git checkout Consistente_B4
Switched to branch 'Consistente_B4'

consi@Leonard MINGW64 ~/documents/Consistente_IT120_Act1 (Consistente_B4)
$ git merge master
Updating 982d29e..7a9885f
Fast-forward
 Background.txt |  1 +
 Education.txt  |  4 ++++
 Profile.txt    |  7 +++++++
 Readme.txt     | 51 +++++++++++++++++++++++++++++++++++++++++++++++++++
 4 files changed, 63 insertions(+)

consi@Leonard MINGW64 ~/documents/Consistente_IT120_Act1 (Consistente_B4)
$ git checkout Consistente_B3 -- Readme.txt

consi@Leonard MINGW64 ~/documents/Consistente_IT120_Act1 (Consistente_B4)
$ git rm Test.py
rm 'Test.py'

git add Readme.txt
git commit -m "New insertion"
