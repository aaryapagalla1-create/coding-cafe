Question 1
--global means the setting applies to Git for my user on all repositories. Without it, the setting would only apply to the current repository.

Question 2
.git appeared in ls -a. It is the hidden folder where Git stores the repository history and other Git information.

Question 3
From my output, there were 3 files shown as changes to be committed: Labs/Lab2.ipynb, Labs/Lab3.ipynb, and README.md. .gitignore was still untracked. The files in .venv are the main thing that would be code I didn't write.

Question 4
The .venv files disappeared from git status because .gitignore tells Git to ignore them. Other things like __pycache__ and .pyc files would also be ignored.

Question 5
.gitignore should be committed because it tells Git what to ignore. Other people using the repository need those same rules.

Question 6
README.md moved from Untracked files to Changes to be committed. git add moved it from the working area to the staging area.

Question 7
Git said 3 files changed in the commit. It also showed the commit hash and the message Lab work so far.

Question 8
My commit starts with cb35c8d. These are used as a short way to identify the commit.

Question 9
The four steps are make changes, stage the change, commit it and then check the status.

Question 10
README.md is the standard file GitHub shows on the main repository page. It gives an introduction to the project.

Question 11
gh auth login logs my GitHub account into the terminal and saves the authentication, so GitHub doesn't ask for my password every time I push.

Question 12
The README.md is shown on the front page since README is the one GitHub shows as the repository's introduction.

Question 13
No. git push only sends the local commits to GitHub, so it doesn't change my local history.

Question 14
A private repository exists on GitHub but only people with access can see it. If it doesn't exist on GitHub, there is no online repository or history there at all.