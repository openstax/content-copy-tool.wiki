#### content-copy.py
This file is the main script in the tool, it contains the `main` function and handles the processing through each of the other scripts.

Here are the basic steps that it takes:
##### Initialization
1. Parse the command line arguments (using `lib/command_line_interface.py`).
2. Reads the settings file 
3. Initializes the logger. The logger has two outputs, the console (logging level INFO) and the log file (which is specified in the settings file) (logging level DEBUG).
4. Creates the Bookmap Configuration and Bookmap (see the details in the lib/bookmap.py section). This bookmap holds the data that the tool operates on.
5. Creates the Copy Configuration and Copier (see the details in the lib/operation_objects.py section).
6. Creates the Role Configuration and Role Updater (see the details in the lib/role_updates.py section).
7. Creates the Content Creator (see the details in the lib/operation_objects.py section).
8. Prints a summary of what the tool will do and then awaits user confirmation.

##### Processing
If the tool is creating placeholders:

###### Creating Placeholders
1. If creating workgroups, for each workgroup in the bookmap, create it on the destination server. On failed creations, those workgroups will be removed from the bookmap and will not continue in the process.
2. For each module in the bookmap, create it on the destination server. If creating workgroups, it will add the module to its corresponding workgroup (see details in the lib/bookmap.py section). If the destination workgroup url is non-empty in the bookmap for this module, it will be added to that workgroup. This gives the ability to add modules to existing workgroups.
3. Save the updated bookmap. When each workgroup and module is created, the id and urls are added to the objects and this information is saved when the creation of the placeholders is complete.

If the tool is copying content:
###### Copying Content
1. Copies the content from source to destination server (see details in the lib/operation_objects.py section).

If the tool is editing roles (this must be done in conjunction with copying):
###### Editing Roles
1. Edits the roles on each module according to the settings file (see details in the lib/role_updates.py section).

If the tool is accepting roles:
###### Accepting Roles
1. Accepts **all** of the pending roles requests for users in the settings file (see details in the lib/role_updates.py section).

If the tool is creating a collection:
###### Creating A Collection
1. Create the top collection based on the input file name.
2. If the tool is creating subcollections for units, for each module in the bookmap, extract the unit title and number. It then adds a subcollection to the top collection for each unit.
3. For each workgroup in the bookmap, create a subcollection in it's appropriate parent collection (i.e. the top collection if there are no units, and the specific unit if there are).
4. For each module in that workgroup, add those modules to the workgroup subcollection.
5. If chapter numbers are '0' or unit numbers are 'APPENDIX', those modules will be added directly to the top collection.
6. If the tool is publishing the collection, it will then publish it.

If the tool is publishing modules:
###### Publishing Modules
1. For each module in the bookmap, the modules is published.

##### Finalizing
1. Print any failures during the processing stage
3. Notify the user that the run is complete