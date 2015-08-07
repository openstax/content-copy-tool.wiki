### lib/bookmap.py

This file contains the bookmap objects and its behaviors. 

The BookmapConfiguration holds the information that allows the bookmap to be interpreted from the input file.

The Bookmap is made up of some metadata about it (i.e. which chapters to operate on, the name of the input file, the bookmap configuration, the delimiter, and if to create workgroups or not) and the bookmap data itself which is abstracted into a separate object. 

The BookmapData object has two lists, one of Workgroup objects and one of CNXModule objects. These objects simply contain the information about the module/workgroup they represent. 

When building the bookmap, the tool reads each line in the input file and parses it into a module object it attempts to read in the data for each column in that might be in the input file. If that data does not exist, it will try to assign a default value. 

Saving the bookmap is straight forward. It writes out the column titles and then iterates through the bookmap data, writing out the data module by module, in the order it was read in. This means that every module in the input will be read in and written out regardless of the chapter selection. If there are columns in the input file that are not understood by the content copy tool, they will be ignored and _not_ written into the output file.