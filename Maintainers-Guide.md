
Here are the steps you should take when merging:

Check which branch the PR was made against -- stuff made against the develop branch should only be merged to develop. Stuff made against    the master branch may be merged to only develop, or both develop AND    master. The criteria I use in this latter situation is: does it    introduce anything new to the API? does it potentially mark a change    in behavior of any sort? If the answer to either of these is "yes",    merge only to the "develop" branch.
Before you begin, do the following:
git fetch origin

```
git checkout master && git rebase origin/master
```

```
git checkout develop && git rebase origin/develop
```

This will get each branch at the latest commit on the canonical repository.

Create a new branch locally for the change, based off the appropriate    branch. Use the prefix "hotfix/" for fixes, and "feature/" for    features; I usually use the PR ID as the branch name.

```
git checkout -b hotfix/2854 master
```

```
git checkout -b feature/2719 develop
```

Pull the changeset in. On the bar that occurs before comments, on the left side is a little "information" icon. Click on this, and you get    a popup dialog showing the steps to take to manually merge. If you click the icon next to the second step, it will copy a "git pull" command to your clipboard. Paste this into your terminal. (Alternately, if you have the "hub" command installed, you can simply type "git merge <url to PR>".)
Review the patch -- run tests, run php-cs-fixer, run a diff, etc. Commit any changes you need to make *in* *that* *branch*.
Checkout the target branch, and merge the change in using the "--no-ff" flag. For changes going to master, you'll need to do both master and develop.
As an example of merging a hotfix for both branches:

```
git checkout master
git merge --no-ff hotfix/2854
git checkout develop
git merge --no-ff hotfix/2854
```

As an example of only a feature:

```
git checkout develop
git merge --no-ff feature/2719
```

The commit message for the target branch should include the merge statement, as well as a line like this:

```
Close #2854
```

If merging to both master and develop, the develop branch should indicate that it's forward porting a fix:

```
Forward port #2854
```

If the fix will close other PRs or issues, also close those in the target branch using the "Fix #..." or "Close #..." notation.

Push your changes.
Delete the local branch.
One note: before merging to the target branch(es), fetch and make sure there aren't other changes; this will help ensure you keep a clean history.

Finally, if a feature is merged to master, flag it for the next maintenance milestone (e.g., "2.0.4"); if merged only to develop, flag it for the next minor release milestone (e.g., "2.1.0"). This will help me autogenerate the changelogs for those versions.