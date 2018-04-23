## A good reason to branch

### Let's start by cloning our repository.

`$git clone git@github.com:dianaserban/resume.git resume`

We used the [git clone](https://git-scm.com/docs/git-clone) command
Now because we're not really allowed to make changes we're gonna make our new branch.

`$git checkout -b task/1-decoupling`
### work work
After some magic we manage to fix issue #2
When using github and issues you can commit using this message:
```
$git add index.html
$git commit -m "After some manual labor we reformated the code this fixes#2"
```
If merged the issue #2 from the issues will be magically resolved!

Now back to the decoupling
### yes milord

After some work whiteout braking the current workflow of the master branch we can create a merge request so that the master owner can approve or reject our changes. 

The master can review the changes by pulling all branches
```
$git pull
```
and changing to the branch task/1-decoupling 
```
$git checkout task/1-decoupling
```
***
Voila a good reason to branch