Welcome to the aminoacid wiki!

# Contribute to the code base

1. **Open an issue on the repo:**

![Capture d’écran 2025-04-16 à 22 58 51](https://github.com/user-attachments/assets/b531e92e-184f-4a3b-8c31-7e3a2ea79841)

![Capture d’écran 2025-04-16 à 22 59 03](https://github.com/user-attachments/assets/51f1f71b-702f-49d4-8182-04fbedecdae4)

2. **Create a new branch on the repo from the issue page**

Note: the branch name will be set automatically with the issue number and name (so pick somethink descriptive and short)

![Capture d’écran 2025-04-16 à 22 59 18](https://github.com/user-attachments/assets/94e7fbf9-3853-4d1b-8c7c-c145b8efa9ba)

3. **In you local repo, on branch main, pull and switch to the new branch**

`git pull`

`git switch new-branch-name`

![Capture d’écran 2025-04-16 à 23 00 49](https://github.com/user-attachments/assets/bf8efa87-9985-498c-8477-ecc6fe3fb09e)

4. **Work on you branch and add your changes to stage**

`git status` allows you to check the state of modified files on your branch

`git add` pass a file (or multiple files) to stage (meaning they will be part of the next commit)

![Capture d’écran 2025-04-17 à 00 01 08](https://github.com/user-attachments/assets/390f6f2c-ff54-4050-8fc4-8c20f189b35b)

5. **Commit the changes on your branch locally**

`git commit -m "commit message (brief description of what you did)"`

6. **Push you branch on the repo**

`git push`

7. **Once your code has been reviewed, merge it to main and push**

Note: you might wanna merge main in you branch first, to incorporate potential changes and fix conflicts.

`git switch main`

`git merge new-branch-name`

`git push`