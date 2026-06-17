# Commands
# Commands

| Purpose | Mac/Linux | Windows CMD | Example |
|----------|----------|-------------|----------|
| Current Folder | pwd | cd | pwd |
| List Files | ls | dir | ls |
| Change Folder | cd folderName | cd folderName | cd project |
| Go Back | cd .. | cd .. | cd .. |
| Clear Terminal | clear | cls | clear |

+----------------------+----------------------+----------------------+----------------------------------+
| Purpose              | Mac / Linux          | Windows CMD          | Example                          |
+----------------------+----------------------+----------------------+----------------------------------+
| Current Folder       | pwd                  | cd                   | pwd                              |
| List Files           | ls                   | dir                  | ls                               |
| Change Folder        | cd folderName        | cd folderName        | cd project                       |
| Go Back One Folder   | cd ..                | cd ..                | cd ..                            |
| Go Home              | cd ~                 | cd %USERPROFILE%     | cd ~                             |
| Clear Terminal       | clear                | cls                  | clear                            |
+----------------------+----------------------+----------------------+----------------------------------+
| Create Folder        | mkdir folderName     | mkdir folderName     | mkdir my-app                     |
| Create File          | touch file.js        | type nul > file.js   | touch app.js                     |
| Delete File          | rm file.js           | del file.js          | rm app.js                        |
| Delete Folder        | rm -r folderName     | rmdir /s folderName  | rm -r test                       |
| Copy File            | cp a.js b.js         | copy a.js b.js       | cp app.js backup.js              |
| Rename / Move File   | mv old.js new.js     | move old.js new.js   | mv app.js main.js                |
+----------------------+----------------------+----------------------+----------------------------------+
| Read File            | cat file.txt         | type file.txt        | cat package.json                 |
| View First Lines     | head file.txt        | N/A                  | head log.txt                     |
| View Last Lines      | tail file.txt        | N/A                  | tail log.txt                     |
+----------------------+----------------------+----------------------+----------------------------------+
| Search Text          | grep "text" file     | findstr "text" file  | grep React app.js                |
| Find File            | find                 | where                | where node                       |
+----------------------+----------------------+----------------------+----------------------------------+
| Run As Admin         | sudo command         | Run CMD as Admin     | sudo npm install                 |
| Change Permission    | chmod 777 file.sh    | N/A                  | chmod 777 script.sh              |
+----------------------+----------------------+----------------------+----------------------------------+
| Running Processes    | ps                   | tasklist             | ps                               |
| Kill Process         | kill PID             | taskkill /PID PID/F  | kill 1234                        |
+----------------------+----------------------+----------------------+----------------------------------+

GIT COMMANDS
+--------------------------------+--------------------------------------+
| Purpose                        | Command                              |
+--------------------------------+--------------------------------------+
| Initialize Git                 | git init                             |
| Check Status                   | git status                           |
| Add All Files                  | git add .                            |
| Commit Changes                 | git commit -m "message"              |
| View Commit History            | git log                              |
| Clone Repository               | git clone URL                        |
| Pull Latest Changes            | git pull                             |
| Push Changes                   | git push                             |
| Create New Branch              | git checkout -b feature-name         |
| Switch Branch                  | git checkout main                    |
| View Branches                  | git branch                           |
+--------------------------------+--------------------------------------+

NODE / REACT COMMANDS
+--------------------------------+--------------------------------------+
| Purpose                        | Command                              |
+--------------------------------+--------------------------------------+
| Check Node Version             | node -v                              |
| Check NPM Version              | npm -v                               |
| Create Vite App                | npm create vite@latest               |
| Install Dependencies           | npm install                          |
| Install Package                | npm install axios                    |
| Start Development Server       | npm run dev                          |
| Create Production Build        | npm run build                        |
| List Installed Packages        | npm list                             |
+--------------------------------+--------------------------------------+
