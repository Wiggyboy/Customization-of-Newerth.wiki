Due to the [recent changed to the public folders from Dropbox](https://www.dropbox.com/help/files-folders/public-folder) the update feature(s) of CoN might fail to work. This article will go through how to correct the link to the update changeset.

The changeset file tells CoN if there is an update, and what files to update. The link is programmed into the source code, however it can be overridden by editing the config file. The config file should be located at: `%appdata%/Lindholm/Customization of Newerth/config.ini`

Opening up the config file will revealing several different settings, in this article we're looking for the ********Setting_Changeset********. For version 3.0.1.5 and previous will have by default (and deprecated) value ````https://dl.dropboxusercontent.com/u/38414202/Customization%20of%20Newerth/changeset.xml````

Correction, in order to get the update feature working again, you'll have to replace this old deprecated value with the new value, so edit the config file with a text editor of your choice, find the row of the ********Setting_Changeset******** variable. Replace the row with the following code: ````Setting_Changeset=http://lindholm.tk/Customization%20of%20Newerth/changeset.xml````

Save the file, start CoN, and let it update.