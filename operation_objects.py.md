### lib/operation_objects.py

This file contains objects that handle the common operations on the data.

The RunConfiguration holds the user's input options.

The Copier does the copying of the content from source to destination servers. It is capable of removing the index.cnxml.html file in the zip if it exists. When copying a bookmap of content, the Copier iterates through each module in the bookmap (excluding modules in excluded chapters) and, once verified that the destination information is present and accurate, will download the module from the source server. It also downloads the rhaptos-deposit-receipt which contains metadata, such as key words. It then updates the roles (if the roles option is set). It then proceeds to upload the multipart file (combined zip with xml metadata file). On a successful upload, the temporary files on the host machine are then deleted.

The ContentCreator handles the creation of workgroups, and the creation and publishing of modules. The http requests used in the following processes are extracted from manipulation of the web application, as if done manually.

Creating a workgroups involves one http post request to the address [servername]/create_workgroup with the workgroup title and some additional verification information as the data.

Creating a module involves three http post requests. The first request is to [servername]/\[workspace\] (will default to personal workspace if no workgroup is specified) with data indicating the creation of a new module. The response url is the address of the second request, the first request contains the IP license that the server needs for the creation of the module. The second request contains the license. The third request is derived from the response url of the second request. This request contains the title of the module and the license (again).

Publishing a module involves two http post requests. The first request is to [module url]/module_publish_description with the message (and some verification information) as the data. The second request is to [module url]/publishContent. 

On successful creations of workgroups and publishing of modules, the id of the newly created (or published) object is returned.

The ContentCreator can also create, populate, and publish a collection (and subcollections).

Creating a collection is similar to creating a module, involving three requests. The license is pulled from the response of the first request and used in the last two. The title of the collection is sent in the last request.

Adding subcollections to a collection is very simple, involving one http request that contains a list of titles. More than one subcollection can be added at once. The function that adds the subcollections returns a list of the created subcollection ids.

Adding modules to either the top collection or a subcollection involves one http request. The function written to do this will accept a list of modules to add to a single location, and add them all one by one.

Publishing a collection is nearly identical to the publication of a module.

