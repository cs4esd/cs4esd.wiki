- [Docker](#docker)
  * [Dockerfile](#dockerfile)
  * [Commands](#commands)
    + [Image](#image)
    + [Container](#container)
    + [Problem solving](#problem-solving)
    + [Docker hub](#docker-hub)
    + [Link (linking one container to another)](#link--linking-one-container-to-another-)
    + [Docker-compose (at services level)](#docker-compose--at-services-level-)
    + [Bind mount](#bind-mount)
- [Kobo](#kobo)
  * [Install](#install)
  * [Architecture](#architecture)
  * [Requests](#requests)
  * [Structure](#structure)
    + [Front end](#front-end)
    + [Back end](#back-end)
    + [Files](#files)
  * [Change favicon.ico](#change-faviconico)
  * [Tips](#tips)
  * [Debugging](#debugging)
    + [JavaScript debugging in Chrome](#javascript-debugging-in-chrome)
    + [Adding default location to a form](#adding-default-location-to-a-form)
    + [Python development environment](#python-development-environment)
- [AWS](#aws)
  * [Setup](#setup)
    + [Create Users](#create-users)
    + [Create EC2 instance](#create-ec2-instance)
    + [Connect](#connect)
  * [File system](#file-system)
    + [Increase file size](#increase-file-size)
  * [Extras](#extras)
    + [Security groups](#security-groups)
    + [Setup IP address](#setup-ip-address)
    + [Start docker when not running](#start-docker-when-not-running)
  * [Resolving disk space issues](#resolving-disk-space-issue)
- [Git commands](#git-commands)
- [Enketo Express](#enketo-express)
  * [Install](#install-1)
    + [Get enketo to look at Kobotoolbox for xml form](#get-enketo-to-look-at-kobotoolbox-for-xml-form)



# Docker

## Dockerfile
    # Use an official Python runtime as a parent image
    FROM python:2.7-slim
    
    # Set the working directory to /app
    WORKDIR /app #directory in python
    
    # Copy the current directory contents into the container at /app
    COPY . /app
    
    # Install any needed packages specified in requirements.txt
    RUN pip install --trusted-host pypi.python.org -r requirements.txt
    
    # Make port 80 available to the world outside this container
    EXPOSE 80 # Not opening the port but enabling docker to be able to use it
    
    # Define environment variable
    ENV NAME World # Setting up a variable 
    
    # Run app.py when the container launches
    CMD ["python", "app.py"] # These are the commands that it will run (app.py is what we need to create)

## Commands

Command to remove all docker containers

    docker rm $(docker ps -a -q)

Remove image completely (de-tags it?!)

    docker rmi <imagename>

Remove all images completely

    docker rmi $(docker images -q)

*You have to pull new versions of dependencies (either rmi them or call them a new name/version). You can put the version name in the tag.*

### Image

Build the image from the files

    docker build --tag=<tagname> . #remember the dot a the end!

List images

    docker image ls

### Container
Start the container (Takes the image and runs it as a container)

    docker run -p 4000:80 <tagname>:<tag> # map from port 4000 on local machine to port 80 on container port. Without :<tag> defaults to 'latest'
    docker run -d -p 4000:80 <tagname>:<tag> # -d runs in background (standing for daemon?)

List the containers

    docker ps
    docker ps -a # brings up stopped containers

Stop the container

    docker stop <containerid>
    docker container stop <containerid>
### Problem solving
Gives lots of information about what is happening on that container including ones that have failed (very verbose dump)

    docker inspect <containerid>

Run command on an existing container

    docker exec -it <containerid> <command> # -it makes it interactive
    docker exec -it <containerid> /bin/bash #get a bash prompt 'exit' to exit

### Docker hub

Login

    docker login

Tag the image

    docker tag <imagetag> <username>/<repository>:<tag>

Push the image

    docker push <username>/<repository>:<tag>

Run the image

    docker run -p 4000:80 <username>/<repository>:<tag>

Pull the image

    docker pull <username>/<repository>:<tag>

### Link (linking one container to another)

    docker run -d --name=rediscontainer redis
    docker run -d -p 80:80 --link rediscontainer <username>/<repository><tag>

### Docker-compose (at services level)
Build and run the app

    docker-compose up

List

    docker-compose ls

Stop

    docker-compose stop
    docker-compose down --volumes #to also remove the data volume used by the Redis container

Take down the front end

    docker-compose -f docker-compose.frontend.yml down

### Bind mount

    version: '3'
    services:
      web:
        build: .
        ports:
          - "5000:5000"
        volumes:
          - .:/code # links the container compose to the local machine folder
        environment:
          FLASK_ENV: development # sets development mode
      redis:
        image: "redis:alpine

Clear out the environment

    docker system prune --volumes

# Kobo

## Install

First setup [Docker](#Docker)

    git clone https://github.com/kobotoolbox/kobo-install.git

Start (& install) it

    python3 run.py

Stop it

    python3 run.py --stop


    ╔═══════════════════════════════════════════════════════════════╗
    ║ Welcome to KoBoInstall!                                       ║
    ║                                                               ║
    ║ You are going to be asked some questions that will            ║
    ║ determine how to build the configuration of `KoBoToolBox`.    ║
    ║                                                               ║
    ║ Some questions already have default values (within brackets). ║
    ║ Just press `enter` to accept the default value or enter `-`   ║
    ║ to remove previously entered value.                           ║
    ║ Otherwise choose between choices or type your answer.         ║
    ╚═══════════════════════════════════════════════════════════════╝
    Where do you want to install?
    [/home/dowd/Desktop/docker/kobo-docker]: 
    Please confirm path [/home/dowd/Desktop/docker/kobo-docker]
            1) Yes
            2) No
    [1]: 
    Do you want to see advanced options?
            1) Yes
            2) No
    [2]: 
    What kind of installation do you need?
            1) On your workstation
            2) On a server
    [2]: 1
    SMTP server: 
    SMTP port [25]: 
    SMTP user: 
    From email address [support@kobo.local]: 
    Super user's username [super_admin]: 
    Super user's password [KNjg69b!Q1YH]: 
    Do you want to activate backups?
            1) Yes
            2) No
    [2]: 
    Cloning into '/home/dowd/Desktop/docker/kobo-docker'...
    remote: Enumerating objects: 56, done.
    remote: Counting objects: 100% (56/56), done.
    remote: Compressing objects: 100% (44/44), done.
    remote: Total 2921 (delta 23), reused 28 (delta 11), pack-reused 2865
    Receiving objects: 100% (2921/2921), 2.10 MiB | 1.81 MiB/s, done.
    Resolving deltas: 100% (1791/1791), done.
    Already on 'master'
    From https://github.com/kobotoolbox/kobo-docker
     * branch            master     -> FETCH_HEAD
    ╔═══════════════════════════════════════════════════════════════════╗
    ║ Administrative privileges are required to update your /etc/hosts. ║
    ╚═══════════════════════════════════════════════════════════════════╝
    Do you want to review your /etc/hosts file before overwriting it?
            1) Yes
            2) No
    [2]: 
    

Visit http://kf.kobo.local/


    ╔════════════════════════════╗
    ║ Ready                      ║
    ║ URL: http://kf.kobo.local/ ║
    ║ User: super_admin          ║
    ║ Password: KNjg69b!Q1YH     ║
    ╚════════════════════════════╝

If you forget the password for super_admin

    sudo docker inspect <containerid> # also in the envfiles

Might have to edit kobo-docker/docker-compose.frontend.yml

    kpi:
        image: kobotoolbox/kpi:2.019.23
        hostname: kpi
    

Look at logs all in one place

    docker logs -f <containername>
## Architecture
## Requests

**get** - tends to have no body as just asking for document

**post** - tends to send data to create a document

**delete** - will delete the data

**put** - update an existing document

**patch** - similar to put but you are just updating the document rather than the whole thing

## Structure
![](https://paper-attachments.dropbox.com/s_191380C3A3E081103A37892029EC5612B1A9C3CB0FE7B7F91556121810B6B24D_1566375763668_file)


[nomnoml](http://www.nomnoml.com/#view/%5Bnginx%5D-%3E%5Bkobocat%5D%0A%5Bnginx%5D-%3E%5Bkpi%5D%0A%5Bnginx%5D-%3E%5Benketo%20express%5D%0A%5Bkobocat%5D-%3E%5Bmongo%5D%0A%5Bkobocat%5D-%3E%5Bpostgres%5D%0A%5Bkobocat%5D-%3E%5Bredis_main%5D%0A%5Bkobocat%5D-%3E%5Bredis_cache%5D%0A%5Bkpi%5D-%3E%5Bmongo%5D%0A%5Bkpi%5D-%3E%5Bpostgres%5D%0A%5Bkpi%5D-%3E%5Bredis_main%5D%0A%5Bkpi%5D-%3E%5Bredis_cache%5D%0A%5Benketo%20express%5D-%3E%5Bmongo%5D%0A%5Benketo%20express%5D-%3E%5Bpostgres%5D%0A%5Benketo%20express%5D-%3E%5Bredis_main%5D%0A%5Benketo%20express%5D-%3E%5Bredis_cache%5D)

### Front end

- **nginx** - loads the static content and routes traffic etc


- **kpi** - *for creating survey forms and reusing assets through a question library*
- **kobocat** and **kobocat-templates** - *for deploying surveys, collecting, and analyzing data*
- **enketo-express** - *HTML5 Web app for collecting data, previewing forms, editing data submissions*

[Source](http://support.kobotoolbox.org/en/articles/592392-software-architecture)

### Back end

- **redis_cache** - xlst is transformation of forms e.g. JSON to HTML
- **redis_main** - celery is a work task view. Asynchronous - from the users point of view Enketo has it but kobocat can still be processing.
- **postgres** - main database
****- **mongo** - backup database

### Files

- **kobo-docker/docker-compose.backend.master.yml** - sets up the database bit
- **kobo-docker/docker-compose.backend.template.yml** - goes into the database setup in a bit more detail
- **.vols** - mapping databases
- **docker-compose.maintenace.yml** - to put it all in maintenance mode
- **docker-compose.frontend.yml** - sets up the front end bit with volume mapping etc. With wait commands
 
![nomnoml.com](https://paper-attachments.dropbox.com/s_54DC77454DCC4CC7616A46FCF997CC4BDC2F08751F778483216D8BB3091EB483_1566382531973_nomnoml.png)

[Source](http://www.nomnoml.com/#view/%0A%5Btemplate.yml%5D-%3E%5Bmaster.yml%5D%0A%5Btemplate.yml%5D-%3E%5Bslave.yml%5D%0A%5Bmaster.yml%5Dor%20-%3E%5Bmaster_overide.yml%5D%0A%5Bslave.yml%5Dor%20-%3E%5Bslave_overide.yml%5D%0A)

Show the log files

    docker-compose -f docker-compose.frontend.yml logs -f kpi
    sudo docker logs kobo-docker_kpi_1

Redis log files

     ./log/redis_cache:/var/log/redis # local:host

Stop/start/restartcd .. services

    docker-compose -f docker-compose.frontend.yml stop enketo_express
    docker-compose -f docker-compose.frontend.yml start enketo_express
    docker-compose -f docker-compose.frontend.yml restart enketo_express


|            | KPI off | KoboCat off | Encato off |
| ---------- | ------- | ----------- | ---------- |
| Submit     | Y       | N           | N          |
| Deploy     | N       | N           | Y          |
| Edit form  | N       | Y           | Y          |
| Preview    | N       | Y           | N          |
| Create new | N       | Y           | Y          |
| Users      |         |             |            |

## Change favicon.ico

You are going to need to use [Git](#Git)

- For Enketo_express

In kobo-docker/docker-compose.frontend.yml

    ./enketo_express/favicon.ico:/srv/src/enketo_express/public/images/favicon.ico:ro

Change icon in local then restart enketo express

    docker-compose -f docker-compose.frontend.yml restart enketo_express
- For kpi
    git clone https://github.com/kobotoolbox/kpi.git

Find the favicons and change
Go to kpi_clone/kpi

    docker build .

Look at images

    docker images

Tag image (normally most recent)

    docker tag <imageid> kpi:local


    python3 run.py --stop
    python3 run.py

[Enketo Express](#Enketo-express)

## Tips

If there is an issue with the preview

    kc.kobo.local/apiv1/user

Run Chrome to load locations on non-ssl site

    /etc/alternatives/google-chrome --user-data-dir="/tmp/mmm" --unsafely-treat-insecure-origin-as-secure="http://ee.kobo.local"

Volumes are mapped at

    kobo-docker/.vols


## Debugging

### Offline maps

To view the files go to a map page and go to Chrome, right-click inspect> application>Storage
Leaflet offline uses ‘local forage’ which stores all of the tiles as Blobs.

### JavaScript debugging in Chrome

Go to the page in Chrome, right-click inspect>sources
Prettify button puts in sensible formatting
If you click on a line it sets a break point which allows you to step through the code line by line. This can cause the browser some problems with large JavaScript files though!

Some features such as HTML5 Geolocation API do not work on localhost. It is necessary to start Chrome in permissive mode:

`/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome  --unsafely-treat-insecure-origin-as-secure="http://ee.kobo.local" --user-data-dir="/tmp/ben_browser"`

### Adding default location to a form

Add latitude and longitude to the ‘default response’ when editing a location question.

### Python development environment

#### Setting up LiClipse

There is a section on django debugging at [kobo-docker github](https://github.com/kobotoolbox/kobo-docker)

Download [LiClipse](https://www.liclipse.com/) and install. Start up LiClipse and create a new project by going to File>Import then General>Projects from Folder or Archive.
Click on 'Next' and select the directory that your kpi folder is in.

To find out where your application is, go to LiClipse>About LiClipse and click on 'Installation Details' and go to the configuration tab. Look for something like
`-vm`
`/Applications/LiClipse.app`
This is the path to the application.

cd to that folder and go to Contents/Eclipse/plugins
`cd /Applications/LiClipse.app`
`cd Contents/Eclipse/plugins`

Find the core pydev plugin and cd to that folder
`cd org.python.pydev.core_7.4.0.201910251202/`

Copy the pydev **pysrc** folder from LiClipse to convenient location
`cp -r pysrc/ ~/Documents/cs4esd/pysrc`

#### Pydev debugging for KPI
To set up pydev debugging for KPI

Edit `/KOBO_DOCKER_INSTALL_DIR/kobo-deployments/envfiles/kpi.txt`
and add the line
`KPI_PATH_FROM_ECLIPSE_TO_PYTHON_PAIRS=KOBO_KPI_CLONE_DIR/kpi -> /srv/src/kpi`

Also it is worth setting the debug mode to `True`
`KPI_DJANGO_DEBUG=True` 

Note that changes to kobo-deployments/kpi.txt are lost if kobo is reinstalled, including when running kobo-install/run.py and asked to overwrite the /etc/hosts IP mappings.

Edit `/KOBO_DOCKER_INSTALL_DIR/kobo-docker/docker-compose.frontend.yml`

In kpi section add following volumes mapping

`      - ../pydev:/srv/pydev_orig`

      `- ../kpi/kpi:/srv/src/kpi/kpi`

      `- ../kpi/kobo:/srv/src/kpi/kobo`

      `- ../kpi/jsapp:/srv/src/kpi/jsapp`

#### Starting debug server
In LiClipse goto Window>Perspectives>Open Perspective>Other and choose 'Debug'.
Go to PyDev>Start Debug Server.

Now restart Kobo. With this configuration you should see following in kpi log file when kpi container starts up (by using `docker logs -f kobo-docker_kpi_1`) 

`Enabling PyDev remote debugging.`

`Setting up PyDev remote debugger path mappings.`

`Adding `PYTHONPATH` modifications to profile.`

`KoBoForm initialization completed.`


To add a breakpoint in the code, add the line (replacing YYY.XXX.YY.XX with the ip address of your computer):

`import pydevd; pydevd.settrace('YYY.XXX.YY.XX')`

for example, in /src/kpi/kpi/deployment_backends/mixin.py

   `def deploy(self, backend=False, active=True):`
        `"""this method could be called "deploy_latest_version()"."""`
        `import pydevd; pydevd.settrace('YYY.XXX.YY.XX')`
        `if self.can_be_deployed:`
            `if not self.has_deployment:`
                `self.connect_deployment(backend=backend, active=active)`
            `else:`
                `self.deployment.redeploy(active=active)`
            `self._mark_latest_version_as_deployed()`
        `else:`
            `raise BadAssetTypeException("Only surveys may be deployed, but this asset is a {}".format(`
                `self.asset_type))`

will add a breakpoint when you deploy a new form



**WARNING** There is currently a bug in the startup script, `/SRC/kpi/docker/setup_pydev.bash` which attempts to inject the values KPI_PATH_FROM_ECLIPSE_TO_PYTHON_PAIRS into one of the pydev source files. For this reason you will see a Server 500 error when you first attempt to test the breakpoint (in example, by deploying a new form). 

If you set the `KPI_DJANGO_DEBUG=True` above, you will see a detailed error message
`SyntaxError at /assets/ajo5Li55udK3VeZXtja8aM/deployment/ invalid syntax (pydevd_file_utils.py, line 86) Request Method: POST Request URL:` 

To correct this you must exec into the kpi container a fix the bug.

1. docker exec -it kobo-docker_kpi_1 /bin/bash
2. vim /srv/pydev/pydevd_file_utils.py 
3. Edit line 83 and 84 to correct tab indent (press esc then :83 then press i to edit then esc again and ctrl z twice!)

`   import os`
`path_map_pair_strings = os.environ['KPI_PATH_FROM_ECLIPSE_TO_PYTHON_PAIRS'].split('|')`
`PATHS_FROM_ECLIPSE_TO_PYTHON =`

to 
`   import os`
`   path_map_pair_strings = os.environ['KPI_PATH_FROM_ECLIPSE_TO_PYTHON_PAIRS'].split('|')`
`   PATHS_FROM_ECLIPSE_TO_PYTHON =`

and similarly for line 90 and 91 

`        import os`
`path_map_pair_strings = os.environ['KPI_PATH_FROM_ECLIPSE_TO_PYTHON_PAIRS'].split('|')`
`PATHS_FROM_ECLIPSE_TO_PYTHON = [tuple([pair_element.strip() for pair_element in pair_string.split('->')]) for pair_string in path_map_pair_strings]`

4. exit 
 (to exit contatiner bash shell) 

#### Tips
To see the environmental variables that are being used use:
`docker inspect kobo-docker_kpi_1`


# AWS

## Setup

### Create Users

IAM>Users>Add users
Add to group
Add tags (just used for administration)

### Create EC2 instance

Choose region (Ben uses Ireland)
Services>EC2>Launch instance>Launch instance
Choose image
Choose instance type (needs to be at least t2.medium)
Review and the launch
You need to generate a private key pair to access the instance
Name your instance and await for it to stop initialising

### Connect

SSH with key

    ssh -i ~/.ssh/GsDowd.pem ubuntu@<ipaddress>
    ssh -i ~/.ssh/GsDowd.pem ec2-user@<ipaddress>

The pem file needs to be set with permissions 400

    chmod 400 GsDowd.pem

To get root user without having to sudo each time

    sudo -s

Then follow the instruction to install [Docker](#Docker) and [Kobo](#Kobo) 

## File system

To see the filesystem and how much space you have

    df -h

The filesystem is mapped onto a volume (which you can see in the aws console)

### Increase file size

Increase the volume size on the AWS console. Then view the size of the partitions using

    lsblk

Once the partition has been added use

    growpart /dev/xvda 1
    resize2fs /dev/xvda1

[Source](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/recognize-expanded-volume-linux.html)

## Extras

### Security groups

Set inbound http incoming

### Setup IP address

Create a elastic ip address and associate it with the instance

### Start docker when not running

    service docker start

## Resolving disk space issue

SSH into the AWS instance

`ssh -i link_to_pem_file ec2_user@server_address.com`

To find what disk space is being used:

`df -h`

To see whether a container or volume is using the disk space:

`docker system df`

To view the space used by one container:

`docker exec kobo-docker_kpi_1 df -h`

To restart the system:

`cd kobo-install`
`python3 run.py --start`
`python3 run.py`

You can also try pruning volumes, but this doesn't seem to be the issue:

`docker system prune --volumes`



Then exit out of the system

`exit`

# Git commands

Clone

    git clone username@host:/path/to/repository
    git clone /path/to/repository

Status

    git status

Add

    git add <filename>
    git add *

Commit

    git commit -m "Commit message"

Push

    git push

Pull

    git pull


# Enketo Express

## Install

    git clone https://github.com/enketo/enketo-core.git


    npm install


    npm start

Go to http://localhost:8005/?xform=comment.xml

Forms are in test/forms

change config.js for map layers


![nomnoml](https://paper-attachments.dropbox.com/s_561B5595A2DABB8B442E13AB30E4D4496EC2A866A12367DCB9332D353ADA554C_1566398754809_image.png)

[Source](http://www.nomnoml.com/#view/%5Bkobotoolbox%2Fenketo_express_extra_widgets%5D%3C-Dockerfile%20%5Benketo_express%5D%0A%5Benketo_express%5D%3C-%5Benketo_core%5D%0A%5Benketo_express%5D%3C-%5Benketo_transform%5D%0A%5Benketo_core%5D%3C-%5Bgithub%20enketo_core%5D%0A%5Benketo_transform%5D%3C-%5Bgithub%20enketo_core%5D)


### Get enketo to look at Kobotoolbox for xml form

- preview the form
- Inspect
- Look for asset_snapshots under network
- Copy the location url
- Put it in the Enketo-core url

E.g. http://localhost:8005/?xform=http://kf.kobo.local/asset_snapshots/ssCAHEyjzu9xrrdkPXffdm.xml

A lot of the code we might want to change is in src/widget/geo

