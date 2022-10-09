# Offline Edit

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

## Important Notes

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
