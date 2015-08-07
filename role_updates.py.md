###lib/role_updates.py

This file contains the code relevant to the role updating and accepting.

The RoleConfiguration object holds the list of usernames for each of the three roles (creator/author, maintainer, and copyright holders), the settings file data, and the destination user credentials.

The roles are updated during the process of copying (hence why the role flag is dependent on the copy flag). The RoleUpdater will edit/add lines to the module's .xml file. It first builds what the string to replace each role's entry in the file. Then it replaces whatever the line in the file is with the freshly built string. 

For role accepting, the RoleUpdater first gathers the users and credentials that will have pending role requests from this run (the users that have "username":"password") entries in the settings file and were used in the roles lines. Next it makes a request to get all of the pending role requests from the destination server for each user, and then sends one request to accept them all (user by user). Because the acceptance request accepts parameters with identical keys (i.e. ids:list=...&ids:list=...) the RoleUpdater builds the parameters into the url instead of using a data dictionary. 
 