These instructions should help people get the (currently experimental) Docker Developer Installation up and running on Windows with a modicum of ease.

> [!WARNING] 
> Over time, this document should become obsolete. Always refer to the original [README.md][0] for the current status and decide whether these instructions out of sync.

## Prerequisites
Ensure that you are running a recent, up to date version of Windows 10/11 with the following installed:

* **[Git for Windows][1]**
* **[Node.js][2]**
* **[Docker Desktop][3]**

## Installation steps
1. Start up Docker Desktop
2. Open Powershell and go to your preferred projects folder. This document assumes `c:\Users\YourNameHere\dev\web\` is your target location:

   ```shell
   cd c:\Users\YourNameHere\dev\web\
   ```
3. Inside your projects folder, check out the Demozoo codebase hosted on Github:

   ```shell
    git clone https://github.com/demozoo/demozoo
   ```
   When the operation is complete, access the newly created Demozoo folder:

   ```shell
   cd demozoo
   ```
4. Create copies of the `.env.example` files required for Demozoo and its Docker containers to function:

   ```shell
   cp .env.example .env
   cp .docker\.env.example .docker\.env
   ```
5. Use the docker compose command to build and start Demozoo in Docker:

   ```shell
   docker compose up
   ```

   This first time setup will take quite a while, as the database import is large, so be patient. Any error messages logged from `demozoo-web` during the import can be safely ignored.
6. When the import is done, `Running the server on http://localhost:8000` should be printed to the console. You should then be able to visit `http://localhost:8000` in a web browser of your choice and Demozoo in a recognizable, albeit un-styled state.
7. Open a new Powershell tab and navigate to the Demozoo project folder (e.g. `c:\Users\YourNameHere\dev\web\demozoo`) and use the Node Package Manger to install Demozoo's dependencies for CSS, JavaScript and icons:
   ```shell
   npm i
   npm run build
   ```

   If you visit http://localhost:8000 after these steps, everything should look as intended.

## Troubleshooting

### Automatic CRLF conversion
If the `$ docker compose up` step ends up with a faulty `demozoo-web` container that refers to missing `/home/demozoo` locations or invalid `python\r` commands, your setup is very likely automatically converting how the project's files store their new lines (e.g. enter/return).

Run the following command in Powershell to verify:

```shell
git config -l --show-origin
```

This will give you a listing of all your git config settings and crucially, in what location they are stored. Be on the lookout for this:

```yaml
core.autocrlf=true
```

This okays your machine to automatically convert files saved with new lines stored in the non-Windows way (LF), to the Windows way (CRLF). That's fine if you are exclusively working on files on Windows, but Docker is *not* Windows.  

Open a text editor and edit gitconfig files containing the above, changing it to:

```yaml
[core]
  autocrlf = false
  eol = lf
```

You should delete your current Demozoo project folder and check out the Demozoo GitHub repository again for good measure.

### Postgres
If the `$ docker compose up` step ends up with a faulty `demozoo-db` container, complaining about rights and 
socket problems, it is very likely that your chosen project location has file and/or user rights settings that do no sit well with postgres.

A workaround would be to comment line 36 in the `docker-compose.yml` file, like so:

```yaml
# - ./.docker/db/pgdata:/var/lib/postgresql/data
```

This will store the database directory _inside_ the docker container instead of on the host files system.


[0]: https://github.com/demozoo/demozoo/blob/main/README.md
[1]: https://git-scm.com/download/win
[2]: https://nodejs.org/
[3]: https://www.docker.com/products/docker-desktop/
