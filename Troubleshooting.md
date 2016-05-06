So when using the content copy tool, something didn't work right... you've come to the right place.

If you are having trouble with the tool (e.g. it's crashing, failing on a module, etc.) you should always make sure that:

* the computer is turned on
* the computer is connected to the internet
* the terminal is in the proper directory
* you have spelled everything correctly (and not used fancy quote marks)
* there are no spaces inside usernames in the settings file (e.g., cwphysics _XML instead of cwphysics_XML)
* the column headers in the input file match those in the settings file *exactly* (e.g., 'Module title' is not the same as 'Module Title' or 'Module title ')
* the command line options also include their supporting option, e.g. ```-c, --copy``` flag must also use ```-r, --roles```, ```publish-collection``` can only be used with the ```-o, --collection``` flag.
* We've found that modules sometimes just fail for no reason, but if you try to copy them over again it works fine. This can be accomplished using successive rounds of input files based on the previous round's output file.

Take a moment to verify that the above statements are true, you'd be surprised how much time you can save, by first checking these things.

If you see an error in the console, one of the first places you should check will be the log file (defaults to `content-copy.log`). The stacktrace will be logged under a DEBUG level, however only the first line will have the DEBUG, look carefully. 

***

### What's the Cause of Your Error?
* You are seeing a ```400 Bad Request``` error when copying content. This may be because the roles are held by at least one user that doesn't exist on the destination server. Did you use the ```-c, --copy``` flag without the ```-r, --roles``` flag? The roles will be the exact same on the destination server as they are on the source server, if one of those users does not exist, the server will not allow the import.

* You are seeing a ```Failed cleaning module zipfile``` error when copying content. This may be because your settings file's ```path_to_tool``` value is incorrect. To check it, run ```pwd``` in a terminal from the tool's top directory. The output of this command should match the ```path_to_tool```'s value. 