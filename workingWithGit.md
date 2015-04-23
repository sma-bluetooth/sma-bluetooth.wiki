# Working with git
Using git with sma-bluetooth

To work with sma-bluetooth source code, you may either create a read-only repository (allowing you to build sma-bluetooth and make local changes, only):

    git clone git://github.com/sma-bluetooth/sma-bluetooth.git

Or you may create a github account and fork the repository into your account, allowing you to push your changes to your fork (for others to see/use) and to provide pull requests in tickets to get your changes incorporated:

    git clone git@github.com:sma-bluetooth/sma-bluetooth.git

configuring git

If this is the only git repo you are using:

    git config --global user.name "Your Name" 
    git config --global user.email you@example.com

If you do already have other repos going, you will be better off using (from the sma-bluetooth checked-out directory):

cd /path/to/sma-bluetooth/
    git config user.name "Your Name"
    git config user.email you@example.com

Please use your real name and a real email address.

The default git push behaviour is inconvenient or dangerous. Without options it will push all matching branches (branches with the same name in the remote and local repository). As above, use --global or run the commands in each repository's checked out directory if you use git for more than just sma-bluetooth.

    git config --global --add push.default nothing

The first prevents any unwanted changes.

    git config --global --add push.default tracking

This configures git to push only the current branch to it's remote tracking branch. That's useful if local branches don't have exactly the same name as the remote branch.

    git push -n should always verified before real pushing. 
---
This was a modified explanation from the Mythtv repo.
