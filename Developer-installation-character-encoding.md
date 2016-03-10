In OS X Lion and up, the default ssh client handles locales differently and might throw a wrench in the works during your Vagrant VM setup.

## Verifying the problem
Simply try to traverse directories in the bash shell and press tab to auto-complete a directory name. If you get a warning of this sort:

    warning: setlocale: LC_CTYPE: cannot change locale (UTF-8)

...you might want to do the following: Edit `~/.bash_profile` and add these two lines:

    export LC_CTYPE=en_US.UTF-8
    export LC_ALL=en_US.UTF-8

Exit the ssh session and reconnect from the terminal (`vagrant ssh`). Retry the directory test and rejoice! You can now continue installing the dependencies without problems.

## So, um. Yeah...

So in case you ignored all of this beforehand and now wonder why postgresql appears to be completely out of its tiny little mind, fix the problem as stated above and do a purge/reinstall:

    sudo aptitude purge postgresql postgresql-8.4 postgresql-common
    sudo aptitude install postgresql

This ought to get things back on track again.