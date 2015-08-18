```
Note that this page is still incomplete!
```

The Idea
========

 - Cheap CA as backup for the regular one in case something went wrong
 - Using a Raspberry Pi
    - Audio only: Using Samson UB1
    - Video + Audio: RPi camera module + USB sound interface
 - Record automatically but do not ingest
 - Make recordings easily accessible via FTP if they are needed

The Hardware
============

Depending on the lecture hall we used different set-ups. For small rooms we wanted an audio backup only (hard to place additional cameras; audio is what failes most of the times dou to lecturers forgetting mics) and used a Samson UB1 USB boundary microphone places near the from of the room.

For larger lecture halls, if possible we placed the Raspberry Pi in the control rooms located at the back end of the halls. There we used an USB audio interface to connect to the lecture halls audio system. and had the Raspberry Pi camera module attached to record a video stream of the lecture, including the presentation.

Hardware we used:
 - [Raspberry Pi](http://raspberrypi.org)
 - [Samson UB1](http://www.samsontech.com/samson/products/microphones/usb-microphones/ub1/)
 - [USB Audio Interface](http://www.dx.com/p/external-5-1-channel-usb-2-0-sound-card-optical-audio-adapter-black-41289)
 - USB Hub with external power supply


Set-Up
======

This guide is based on Raspbian. Make sure you have installed and configured Raspbian properly and updated it to the latest state using `apt-get update` and `apt-get upgrade`. If you are going to use the camera module, please also make sure to activate it using `raspi-config`.

PulseAudio
----------

When it comes to audio recording on the Raspberry Pi, the best results we got using pulseaudio for recording. Usually, pulseaudio would be dynamically started for each user separately, but since we have one recording process only, we will run pulseaudio in system mode.

Install PulseAudio on Raspbian:
    sudo apt-get install pulseaudio

Now make sure to run PulseAudio in system mode by editting `/etc/default/pulseaudio` and setting

    PULSEAUDIO_SYSTEM_START=1

Then edit `/etc/pulse/system.pa` and set

    #load-module module-suspend-on-idle     <-   Comment this out
    load-module module-native-protocol-unix auth-anonymous=1

Finally start pulseaudio

    sudo service pulseaudio start
    sudo update-rc.d pulseaudio enable

PyCA
----

    TODO: How to install pyCA

Let's say you want to have a backup for a capture agent called `agent-42-e05`- Edit `pyca.conf` and set

    [agent]
    name             = 'agent-42-e05'
    backup_mode      = True
    [capture]
    command          = '/home/pi/rec.sh {{time}} {{dir}} {{name}}'
    [server]
    url              = 'http://your.matterhorn:8080'
    username         = 'USER'
    password         = 'PASSWD'

This will make pyCA start recording everytime `agent-42-e05` should record something but will leave everything on the local storage. As capture command we specified `/home/pi/rec.sh`. This will let us specify complex custom capture commands which would be hard to specify in one command. The script will get the recording duration, directory and name passed.

    TODO: Describe rec.sh

ProFTPd
-------

First install ProFTPd. Asked for the installation type, choose `standalone`

    sudo apt-get install proftpd-basic

Edit `/etc/proftpd/proftpd.conf` and set or change the following settings to jail users to their home folder and use a simple file based authentication:

    DefaultRoot          ~
    RequireValidShell    off
    AuthOrder            mod_auth_file.c  mod_auth_unix.c
    AuthUserFile         /etc/proftpd/ftpd.passwd
    AuthPAM              off

Now create the authentication file and add a valid user. Make sure the user and group id is the same for this user and the user you use for pyCA recordings to avoid permission problems:

    cd /etc/proftpd/
    sudo ftpasswd --passwd --name pi --uid 1000 --gid 1000 \
      --home /home/pi/pyCA/recordings --shell /bin/false

Finally start up ProFTPd and make sure it's automatically started on reboot:

    sudo update-rc.d proftpd enable
    sudo service proftpd restart


Automatic Data Retrival and Storage
-----------------------------------

Since the Raspberry Pis primary storage is an SD card we can only store a couple of recordings before the storage is full. One way to solve this problem would be to automatically delete old recordings to have something like a ring buffer. Another way would be to have the CA itself push the recordings to a central storage, e.g. by mounting an NFS share. A third way, and thats what we will be doing, is to have the central storage server retrieve all recordings over night which can be easily doneusing our previously set-up FTP server.

Install ncftp:

    sudo yum install ncftp

Now start ncftp, log into the capture agent (use the `open` command) and finally save the connection (including the password) as bookmark under a descriptive name like `pyca-backup`.

    TODO: ... 

## Alternative way Copy Recordings to Central Storage (Rsync)
----------------------------------------------------------
 Copy Files with Rsync over ssh 
   
    open a Console on the Server with connected Storage.
    copy ssh key with:
    ssh-copyid user@backupcaptureagent.name

### write a small sh script

    #!/bin/sh
    rsync --remove-source-files --recursive user@backupcaptureagent.name:/home/pi/pyCA/recordings/*            /data/backup-capture-agents/backup/ --log-file=/tmp/rsync.log
---
    put the sh-script in crontab