# Warning: How to migrate
## **From _1.6.x_ to _2.x.x_**
The data structure of the files is completely different between 1.6.x and 2.0.0. Thus, files are not compatible between those versions.  
I created a converter that will replace old files by the new file structure.  
You can find the converter there: https://github.com/Nokorbis/ar-command-signs/releases/tag/Updater-2.0  

To update your files, do the following: 
1. Download the Updater from the link above
1. Make sure your minecraft server is shutdown
1. For safety, **save your /plugins/CommandSigns/** folder somewhere in case you'd have an issue with the new version (The Updater makes a copy of the edited files but caution is never useless)
1. Place the Updater at the root of your minecraft server folder (not in the plugins)
1. run the console command: `java -jar CommandSignsDataUpdater.jar` (CommandSignsDataUpdater.jar should be replaced by the name of the .jar you downloaded if you renamed it)
1. (Optional) Delete the Updater from your minecraft server folder

(Don't forget to put the new plugin version in your **/plugins/** folder)

***


## From _1.4.x_ and above to _1.5.3_
In the 1.5.3 version, I changed the name of the plugins to be CommandSign**s** instead of CommandSign (I added a "_S_").  
It means the folder in which the data is stored will have a different name. Before starting your server, rename the /_plugins/CommandSign_ folder to **/plugins/CommandSigns**.  
If you have started your server before renaming. Just stop it and copy/paste the data from the old folder (without the ending S) into the new folder (with the ending S)  

If you have set your own messages for the plugin, you may delete your "messages.properties" file as it has been reworked.


***

# Old versions
## From _1.x.x_ to _1.4.0 +_

In the version "1.4.0", I changed the way Command Blocks were saved in files.  
I added a small converter in this version to transform the old version files into the new version.  
If you were using the plugin before the version 1.4.0, save your data files in case there would be an issue during the conversion and place the 1.4.0 plugin into the plugins folder. Start your server and let it run the conversion of your files.  
**/!\ I deleted the converter in the 1.5.0 version of the plugins, so use the 1.4.0 if you need to convert your data files !**