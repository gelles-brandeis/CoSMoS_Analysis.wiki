The program will fetch and store files from locations specified through a user-created Matlab file, `filelocations.dat` containing the `FileLocations` structure.  The `filelocations.dat` file is most conveniently placed in the `gui_files` directory.  A `filelocaitons.ref` Matlab file is already present in the `gui_files` directory to illustrate one example of the `FileLocations` structure.  If the `filelocations.dat` file is not found upon startup, the program will not respond and the user will merely see error messages in response.  Once created, the `filelocations.dat` need only be accessed by the user to alter the locations where imscroll stores or fetches files. 

As an example, to define and store the FileLocations structure the user types from within Matlab:

    >>FileLocations.data ='p:\matlab12\larry\data\'
    >>FileLocations.avis ='p:\matlab12\larry\avis\'
    >>FileLocations.mapping = 'p:\matlab12\larry\data\mapping_files\'
    >>FileLocations.gui_files = 'c:\larry\matlab\fig-files\CoSMoS_Analysis\imscroll\gui_files\'

And then saves the file:

    >>save c:\larry\matlab\fig-files\CoSMoS_Analysis\imscroll\gui_files\filelocations.dat FileLocations

Having these user-defined directories saves the user from constantly navigating directories to fetch and store files.  The files defined in FileLocations are used for the following purposes:

*    data: Directory to store results such as lists of selected spot coordinates, integrated fluorescence traces, locations of detected spots and detected binding event intervals.

*    avis: Directory for avi files that may be created by the program.  This feature is really obsolete in that we now use more flexible utility programs for this purpose.

*    mapping:  Directory in which the program stores and retrieves files containing information for mapping AOI (areas of interest) coordinates.

*    gui_files:  Directory in which the program stores filelocations.dat, pre-set magnification values and transient lists of AOI coordinates.