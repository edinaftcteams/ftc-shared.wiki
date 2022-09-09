# Blocks

Blocks is a great way to get code running quickly.

## Source Control

One problem with Blocks has been protecting your code using source
control. Hopefully this will be addressed by FIRST in the future. In the
mean time the following procedures will keep you from experiencing that
"Oh no..." moment.

**You must backup your code!**

Code stored in only 1 location (Rev Control Hub, laptop, Chromebook,
flash drive, etc.) is not enough! You can learn this lesson the hard way
when your control hub dies during inspection at you first competition,
or define your backup plan now and stick with it.

In Android Studio, GitHub is the recommended tool for protecting your
code. Unfortunately it currently takes a few more manual steps to make
Blocks, OnBot Java and GitHub work together. But it can be done and the
instructions are below.

> **NOTE: If you figure out a simple solution for using Blocks and
> OnBot Java with GitHub please share it.**

## Blocks and OnBot Java Backup

Blocks and OnBot Java now have a *Backup / Restore* tab with a *Backup
Files* button which creates a zip file that contains all .xml
configuration files, Blocks .blk and .js files and OnBotJava .java files
and copies it to your computer. The file name will be displayed next to
the *Backup Files* button after it is created. Clicking on this file
name you will go to the file's location on your computer. Save that
location to your desktop so it is easy to locate when you need it!

To restore files to the Rev Control Hub use the *Choose Files to
Restore* button on the *Backup / Restore* tab.

### Recommended Backup Process

1. After every coding session, or more often if you make a lot of
   changes, backup your work using the *Backup Files* button.
2. Connect a second computer to your control hub and use the *Backup
   Files* button to create a backup on that computer. You now have the
   code backed up on 2 separate devices.
3. If you don't have a second computer available, copy the backup zip
   file to a flash drive or somewhere on the cloud.
4. ***Do this every time you edit code, all season long!***

This may seem a little cumbersome, but until GitHub is integrated into
Blocks and OnBot Java, it is better than losing you code!

## Blocks and OnBot Java in GitHub

Since GitHub is the method used to protect your code when using Android
Studio and is also used in FRC, setting up GitHub with Blocks and OnBot
Java gives you some experience that will be useful in the future.

### Install Git and GitHub Desktop

1. Install Git from this link https://git-scm.com/.
2. Install GitHub Desktop from this link https://desktop.github.com/.
3. Have each mentor and coder create a GitHub account.
4. Run GitHub Desktop and select *Add existing repository...* from the
   *Add* dropdown in the upper left hand corner.
5. Enter the path to the folder containing the zip backup files created
   above. A message will appear indicating that the directory is not a
   repository, and asking if you want to create it instead.
6. Click on the *create a repository* link.
7. On the *Create a new repository* dialog change the contents of the
   *Name* field to this year's game (powerplay).
8. Click *Create repository*. This will add a GitHub folder and a file to the local path you entered in step 5.
9. Click the Publish button to create the repository on GitHub in your
   team organization.

#### GitHub Commits

Whenever you perform your backups a new zip file will added to the local
repository (your local backup folder.) In order to move that to GitHub
in the cloud yo need to *commit* the new file.

Do this after every backup.

1. Run GitHub Desktop and select you repository.
2. Fill in the Summary and the Description fields with some
   **meaningful** information and click the *Commit* button.
3. Then click the *publish* button to move the file to the cloud.

## Offline Edit

Usually Blocks programming is done while connected to the robot
controller. The disadvantage to this is the need to be connected for
programming. Blocks has a built-in editor for offline programming. Here
are the steps for installing it.

1. Connect to your controller from your laptop browser:
   192.168.43.1:8080
2. Click on "Program and Manage".
3. Click on "Blocks".
4. Click on "Download Offline Blocks Editor". This will download an zip
   file to your download folder.
5. Unzip the downloaded file into a new folder.
6. To run the offline editor, click on the index.html file in your new
   folder.
7. Create or edit your Op Modes.
8. To upload the Op Mode to the controller, select the Op Mode(s) and
   click "Download Selected Op Modes". This will create .blk files in
   your download folder.
9. Now reconnect to your robot controller (step 1 above) and click
   "UpLoad Op mode". Click on "Choose File" and select the .blk file in
   your download folder. Click "Ok". The Op Mode will now be on your
   controller.

### Important Notes

- The zip created when you click "Download Offline Blocks Editor" will
  be created with a name similar to
  **configfile**_offline_blocks_editor.zip where **configfile** is the
  name of the active config file on your control hub. If you have
  multiple config files, then you will want to create multiple offline
  editors to match you config files. Just put each editor in its own
  folder.

- Multiple users can connect to the controller at the same time, just
  edit using unique op mode names. Using this takes some cooperation to
  make sure you don't mix up code.
