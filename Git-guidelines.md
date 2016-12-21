[DRAFT]
Here some guidelines useful if you want contribute to dreamos:

## Creating pull requests
* Keep Pull Requests as small as possible. 
* Every pull request should contain a single feature, single bug fix, single task, etc. Please avoid to create a big pull request that contains different updates.
* Give a meaningful title to the pull request, and if there is an issue/task related, please mention it in the description.

## Testing pull requests
If you want to test a pull request (assume that you already are on main repository): 

1. Create a new branch from the pull request:

`git fetch origin pull/ID/head:branch_name`

2. Checkout the new branch:
 
`git checkout branch_name`

3. Test the changes!
4. Once you are happy with your test, you can delete the branch with: 

`git branch -d branchname`