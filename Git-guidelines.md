[DRAFT]
Here some guidelines useful if you want contribute to dreamos:

## Creating pull requests
* Keep Pull Requests as small as possible. 
* Every pull request should contain a single feature, single bug fix, single task, etc. Please avoid to create a big pull request that contains different updates.
* Give a meaningful title to the pull request, and if there is an issue/task related, please mention it in the description.

## Testing pull requests
If you want to test a pull request (assume that you working on your own fork): 

1. **(Only if you are on your own fork)**
You must add a new remote that points to the original fork,

`git remote add upstream https://github.com/inuyasha82/DreamOs.git`


2. Create a new branch from the pull request:

`git fetch upstream pull/ID/head:branch_name`

3. Checkout the new branch:
 
`git checkout branch_name`

4. Test the changes!
5. Once you are happy with your test, you can delete the branch with: 

`git branch -d branchname`