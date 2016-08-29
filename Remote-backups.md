# The background

We need a way of moving backups off the Demozoo server to a remote location, and doing it in such a way that an attacker who gains access to the server doesn't also gain credentials to log in to the remote location and trash the backups. We will do this by having remote servers that log in on a schedule and pull the backup files. This is how...

All commands should be run as an ordinary user - not root.

# Create a public SSH key

First, run:

    ls ~/.ssh

If you already have a file called `id_rsa.pub` or `id_dsa.pub`, you can skip this step.

    ssh-keygen -t rsa -C "your_email@example.com"
    # Just press enter to accept the defaults, when prompted to specify the output file and set a passphrase.
    ssh-add ~/.ssh/id_rsa

# Send the public key to Gasman

    cat ~/.ssh/id_rsa.pub

and paste the output into an email to Gasman, who will add it to the list of keys that can log in. You should then be able to run:

    ssh backups@www1.demozoo.org

and get a message saying "This account is restricted by rssh." If you get a password prompt instead, it hasn't worked...

# Create a folder to store the backups

    mkdir ~/demozoo-backups/
    chmod 700 ~/demozoo-backups/

The 'chmod' line sets permissions on the file to yourself only. Particularly relevant if this is a shared server, because we really don't want people grabbing backup files for themselves...

# Add the scheduled task

    crontab -e

This will open up a file (creating it if it doesn't exist already) defining a list of commands to be run at specified times. Add the following line at the bottom:

    22 3 * * 6 scp -q backups@www1.demozoo.org:/home/demozoo/demozoo/data/demozoo.sql.gz ~/demozoo-backups/demozoo-`date +\%Y-\%m-\%d`.sql.gz

The 30 3 * * 6 means "At 03:30 on the 6th day of the week (Saturday), regardless of what day of the month or what month it is, run this command". Feel free to adjust the timings so that we're not all hitting the server at the same moment.
