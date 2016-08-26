At first load of the plugin (_since version_ _1.5.1_), Command Signs will create a _"messages.properties"_ file in its folder.   
This file can be edited so that you can customize the message you want to be shown by the plugin.  
[You can find a more readable version of the file here](https://github.com/Nokorbis/ar-command-signs/blob/master/src/main/resources/messages.properties)  

# How does it work ?
The part of the lines that are on the left of the equal (**=**) is the key that the plugin is going to use to know when it has to display the custom message. It has to stay this way so you **cannot** change it!
The part of the lines that are on the right of the equal (**=**) is what will be displayed by the plugin and the part that you can edit.

## Placeholders
There are many placeholders in the file that will be replaced by the plugin according to the context. Placeholders are between brackets (_{ }_)
Some examples : 
> {NUMBER}  
> {POSITION}  
> {NAME}  
> {PRICE}  
> ...    

You cannot change them but you might remove them from the line if you want. (But this is not wise)

## Colours
There are many colours in the file. They are all preceded by "**&**" (this symbol is important).
![Minecraft text formatters](http://static.planetminecraft.com/files/resource_media/screenshot/1411/pic7812_lrg.jpg)