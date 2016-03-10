**Note: This is probably outdated, but better than nothing :-)**

Tested in [Vagrant](http://vagrantup.com/) on a fresh Ubuntu Lucid32 VM. Running the site in a VM is not a particular recommendation (although it could be useful, especially on Windows) - it's just to ensure that these instructions can be reproduced consistently. Obviously, the further your computer is from a stock Ubuntu box, the more deviations you'll have to make from these steps...

## Vagrant setup (optional - only if you want to run the site in a Vagrant VM...)

**Note: This is probably outdated, but better than nothing :-)**

Tested in [Vagrant](http://vagrantup.com/) on a fresh Ubuntu Lucid32 VM. Running the site in a VM is not a particular recommendation (although it could be useful, especially on Windows) - it's just to ensure that these instructions can be reproduced consistently. Obviously, the further your computer is from a stock Ubuntu box, the more deviations you'll have to make from these steps...

## Vagrant setup (optional - only if you want to run the site in a Vagrant VM...)

Follow the [Vagrant's Getting Started docs](http://vagrantup.com/v1/docs/getting-started/index.html]
(vagrant box add lucid32 http://files.vagrantup.com/lucid32.box might come in hand :) )
With Vagrant and the lucid32 base box installed:

    vagrant init lucid32

Edit the created Vagrantfile to include these lines (somewhere between `Vagrant::Config.run do |config|` and `end`):

    # Fix to connectivity drop on pip install: https://github.com/mitchellh/vagrant/issues/516#issuecomment-3998630
    config.vm.customize(["modifyvm", :id, "--nictype1", "Am79C973"])
    # Forward port 8000 (the default for Django's dev webserver) to port 8111 on the host
    config.vm.forward_port 8000, 8111
**EDIT:I believe this is the correct syntax : config.vm.network "forwarded_port",guest: 8000, host: 8111**

Start up the VM and SSH in to perform the rest of the installation:

    vagrant up
    vagrant ssh

## Install system dependencies

**Note:** If you're a Mac user running OS X Lion or higher, check if your ssh session's character encoding is properly set ''before'' installing the system dependencies. [Here's how...](https://github.com/demozoo/demozoo/wiki/Developer-installation-character-encoding)

    sudo apt-get update
    sudo apt-get install build-essential -y
    sudo apt-get install postgresql -y
    sudo apt-get install git-core -y
    sudo apt-get install python-pip -y
    sudo apt-get install python-dev -y
    sudo apt-get install libpq-dev -y
    sudo apt-get install python-xapian -y

## Set up virtualenvwrapper

virtualenv and virtualenvwrapper provide a 'sandbox' for your Python packages, so that we can manage the Python dependencies of Demozoo independently of anything else installed on your system.

    sudo pip install virtualenvwrapper
    echo "source /usr/local/bin/virtualenvwrapper.sh" >> ~/.profile
    source /usr/local/bin/virtualenvwrapper.sh
    mkvirtualenv demozoo

(This will create a virtual environment named 'demozoo' and drop you into it. In future, you can return to this virtual environment with the command: `workon demozoo`)

## Set up access to Github
Generate an SSH key that you can use to identify yourself to Github (skip this step if you have one already):

    ssh-keygen -t rsa -C "my-email@example.com"

(press enter to accept all the default settings)

    cat ~/.ssh/id_rsa.pub

and paste the output into the 'Add SSH Key' form on https://github.com/settings/ssh

## Check out the source from Git

    mkdir demozoo
    cd demozoo
    git clone git@github.com:gasman/demozoo.git
    cp local_settings.py.example local_settings.py

## Install Python dependencies

    pip install -r requirements.txt

The Xapian bindings cannot be installed through pip, so we have to install them separately (which we've done above, via apt-get) and symlink them manually into our virtualenv:

    ln -s /usr/lib/python2.6/dist-packages/xapian.py ~/.virtualenvs/demozoo/lib/python2.6/site-packages/
    ln -s /usr/lib/python2.6/dist-packages/_xapian.so ~/.virtualenvs/demozoo/lib/python2.6/site-packages/

## Set up the database

Rather than faff around with individual database user permissions, I prefer to give all local users access to the postgres account and use that. Edit /etc/postgresql/8.4/main/pg_hba.conf and change the line

	local   all         postgres                          ident

to

	local   all         postgres                          trust

Reload postgres to make this take effect, then create and initialise the database:

    sudo /etc/init.d/postgresql-8.4 reload
    createdb -Upostgres demozoo
    ./manage.py syncdb
    ./manage.py migrate


## Install Node.js, npm, Less

We use the [LESS](http://lesscss.org/) processor to make our CSS files nicer to work with - this requires installing the 'lessc' command line tool, which is built in Javascript on top of node.js.

Install node.js, which bundles npm, the Node Package Manager (see http://nodejs.org/download/ for Mac / Windows builds):

    cd ~
    wget http://nodejs.org/dist/v0.8.7/node-v0.8.7.tar.gz
    tar xzf node-v0.8.7.tar.gz
    cd node-v0.8.7
    ./configure
    make
    sudo make install

Install Less using npm:

    sudo npm install less -g

If installed correctly, the command 'lessc' should return 'lessc: no input files'.

## Start the webserver

    cd ~/demozoo/demozoo
    ./manage.py runserver

or, if you want to make it available to external connections (necessary if you're running in a VM):

    ./manage.py runserver 0.0.0.0:8000

You should now be able to visit http://localhost:8000/ in your browser (or http://localhost:8111/ if you're using the Vagrant port forwarding setup above) and bring up a local copy of Demozoo. Hurrah!

## Optional extra bits (still to be documented)
Amazon AWS/S3 (for screenshot uploads and database backups); Fabric (deployment); Yahoo Placefinder API (for place name lookups); Celery (for background tasks; currently, scene.org spidering)