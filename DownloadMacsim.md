# Setup Instructions

We will use our internal repo(macsim_devel) for development and periodically sync to public version.
If you already forked macsim, you need to redo your changes on macsim_devel.

First three steps need to be done only once during setup. Steps 4-8
should be done each time you make changes.

Step 1. Fork the macsim repository (press fork button on the top right
corner https://github.com/gthparch/macsim_devel)
Read more here: https://guides.github.com/activities/forking/

Step 2. Clone the forked repository.

    $ git clone https://github.com/<username>/macsim_devel macsimComponent

Step 3. Add devel repository as remote.

    $ git remote add devel https://github.com/gthparch/macsim_devel

Step 4. Create branch

    $ git checkout -b <branch_name> origin/master

(you can create your own topic branches based off of your fork, read more https://guides.github.com/introduction/flow/)

Step 5. Make changes to code, build and commit them.

    $ git add .
    $ git commit -m "Commit message"

Step 6.('''optional''') When you are ready to push changes, rebase your changes on
master of devel repo.

    $ git fetch --all
    $ git rebase devel/master

Step 7. Push your changes to your repository

    $ git push origin <branch_name>:<branch_name> # explicit
(or)
    $ git branch --set-upstream-to=origin/<branch_name>
    $ git push                                    # implicit

Step 8. Once your change is pushed, goto github. You can then create a
pull request or merge your code in gthparch/macsim_devel.

## Other steps

To update your repository:

    $ git fetch --all # this will fetch all the latest changes
    $ git rebase <remote>/<remote_branch>

To update your branch implicitly:
    
    $ git branch --set-upstream-to=<remote>/<remote_branch>
    $ git pull --rebase

Sync with public macsim:

Add fork of the public macsim repo as another remote.

    $ git remote add public https://github.com/<username>/macsim

Push to public fork:

    $ git rebase public/master
    $ git push public <branch_name>:<branch_name>

Now you can create pull request which will run regression tests.
Once regression passes, review the code(we can also assign reviewers)
Once review is done, you can merge the new code to public repository

    $ git remote -v

will list all the remote repositories. You should have the following:

    origin -> https://github.com/<username>/macsim_devel
    devel -> https://github.com/gthparch/macsim_devel
    public -> https://github.com/gthparch/macsim

