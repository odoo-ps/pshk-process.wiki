# Git Crash Course

Here are some common useful git commands during development

---

## Cloning
```shell
git clone {ssh:link}
```
Use SSH for cloning since some repositories may only be accesses using SSH cloning.

---

## Add, Commit, Push

```shell
git add {files_to_include}
git add . # to automatically add everything

git commit -m "{commit_message}"
git commit # to open it in interactive mode

git push {remote} {branch}
git push origin 14.0-lpj # example
git push origin HEAD # HEAD to refer to current branch
```

---

## Squash Commits
Often when pushing to staging/production branch, you keep it at 1 commit per task.

```
git rebase -i HEAD~{num_commit_to_squash}
# use fixup to squash
```

![git_1](https://github.com/odoo-ps/pshk-process/blob/master/img/git/git_1.png) 
![git_2](https://github.com/odoo-ps/pshk-process/blob/master/img/git/git_2.png) 
![git_3](https://github.com/odoo-ps/pshk-process/blob/master/img/git/git_3.png) 
![git_4](https://github.com/odoo-ps/pshk-process/blob/master/img/git/git_4.png) 

## Rewrite History
The same way you squash commit, you can also Rewrite the history of your commits using rebase 

```
git rebase -i HEAD~{num_of_commit}
```
![git_5](https://github.com/odoo-ps/pshk-process/blob/master/img/git/git_5.png) 
![git_6](https://github.com/odoo-ps/pshk-process/blob/master/img/git/git_6.png) 
![git_7](https://github.com/odoo-ps/pshk-process/blob/master/img/git/git_7.png) 
![git_8](https://github.com/odoo-ps/pshk-process/blob/master/img/git/git_8.png) 

To delete commit, use "d" on the interactive rebase (instead of "f' for fixup).

However, it's very important to keep note that rewriting history is quite costly ESPECIALLY if some of your commits have been pushed to remote repository.

---

## Cherry-pick
In instances where you want to adopt a commit from another branch, you can use cherry-pick.

A big use of this is usually in SH where you want to change the code you push to staging branch.

What you would usually do is delete the commit you made for the particular task and then cherry pick a new one.

```
git cherry-pick {commit_id}
```

To get commit id you can do `tig` and click `Enter` on the specific commit you want	
![git_9](https://github.com/odoo-ps/pshk-process/blob/master/img/git/git_9.png) 