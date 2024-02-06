# Second day learning of Internship

## 1.What is Git Branch
•	A Git branch is like a separate timeline within a project's development history.
 
•	It allows you to work on new features or fixes without affecting the main project until you're ready. 

•	Once your changes are tested and complete, you can merge them back into the main branch.

## 2. What is Git merge
•	Git merge is a command used to combine changes from one branch into another, typically bringing the changes made in a feature branch into the main branch. 

•	This process integrates the divergent histories of different branches, incorporating the changes seamlessly and preserving the project's overall progress.

## 3.What is Checkout code
•	Checking out code in Git means switching your local working directory to a specific version of the project stored in the repository. 

•	It allows you to access different branches, commits, or versions of files, enabling you to work on specific features, fixes, or experiments. 

•	It is selecting a particular snapshot of your project's history to interact with locally.

## 4.Commit code to newly created branch
•	Committing code to a newly created branch in Git means saving your changes locally and associating them with a specific branch name. 

•	This action ensures that your modifications are isolated within the new branch and ready to be shared or collaborated on with others.

•	It's like putting your work-in-progress in a designated space, separate from the main project, until it's ready to be integrated.
         
	To commit code to a newly created branch in Git, you typically follow these steps:

1)	Add your changes to the staging area:

	git add .

This command adds all modified files to the staging area. 

2)	Commit your changes with a meaningful message:

	git commit -m "Your commit message here"

Replace “Your commit message here” with a brief description of the changes you've made.

3)Push your changes to the newly created branch:

	git push origin <branch_name>

Used to push the commits made in a local branch to a branch with the same name on the remote repository

## 5.	Open Pull Request from new branch to main branch.
•	To merge a new branch into the main branch in Git, first ensure you're on the main branch (git checkout main). 

•	Then, merge the new branch into main (git merge <new_branch_name>). 

•	Finally, resolve any conflicts, commit the changes, and push the merged main branch to the remote repository.

	To open a pull request from a new branch to the main branch in Git, follow these steps:

1)	Commit your changes to the new branch:
git add .
git commit -m "Your commit message here

2)	Push the changes to the new branch on the remote repository:
git push origin <new_branch_name>

5)	Go to your GitHub repository in a web browser.
6)	Click on the "Pull Requests" tab.
7)	Click on the "New pull request" button.
8)	 Select the base branch (usually the main branch) and compare branch (your new branch).
9)	 Review the changes and add a title and description for your pull request.
10)	 Click on the "Create pull request" button to open the pull request.


## 6.	Understand branch naming conventions.
•	Basic Rules:
1.	Lowercase and Hyphen-separated: Stick to lowercase for branch names and use hyphens to separate words. For instance, feature/new-login or bugfix/header-styling.
2.	Alphanumeric Characters: Use only alphanumeric characters (a-z, 0–9) and hyphens. Avoid punctuation, spaces, underscores, or any non-alphanumeric character.
3.	No Continuous Hyphens: Do not use continuous hyphens. feature--new-login can be confusing and hard to read.
4.	No Trailing Hyphens: Do not end your branch name with a hyphen. For example, feature-new-login- is not a good practice.
5.	Descriptive: The name should be descriptive and concise, ideally reflecting the work done on the branch.

## 7.	Feature branch concepts
•	Feature branches in Git are separate branches created to work on specific features or functionalities within a project.

•	They isolate development work, allowing developers to focus on implementing new features without affecting the main codebase. 

•	Once the feature is completed and tested, it can be merged back into the main branch, ensuring a controlled and organized development process.

•	Feature branches facilitate collaboration, code review, and seamless integration of new features into the project.
## 8. Merge the new branch in to main branch

•	Switch to the main branch:
git checkout main

•	Pull any changes from the remote main branch to ensure it's up to date:
git pull origin main

•	Merge the new branch into the main branch:
git merge <new_branch_name>

•	Resolve any merge conflicts if they occur.

•	Commit the merge if necessary.

•	Push the changes to the remote repository:
               git push origin main




