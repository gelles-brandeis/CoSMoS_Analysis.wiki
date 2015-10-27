The program is called with a single argument `foldstruc`, but that argument is a structure that can specify multiple images files and one file with drift information.  If your images are stored in stacked tiff files, then you for example supply the full path to the tiff files:

    >>foldstruc.folder= 'P:\image_data\B29p24a_248_fov1.tif '
    >>foldstruc.folder2= 'P:\image_data\B29p24a_248_fov2.tif '
    >>foldstruc.folder3= 'P:\image_data\B29p24a_248_fov3.tif '
    >>foldstruc.folder4= 'P:\image_data\B29p24a_248_fov4.tif '
    >>foldstruc.folder5= 'P:\image_data\B29p24a_248_fov5.tif '

Note that in the above definitions that the first member is NOT numbered (foldstruc.folder), but all files past the first member are numbered (foldstruc.folder2, etc. and the program allows up to 5 input tiff files).
	
If you are instead using [Glimpse](https://github.com/gelles-brandeis/Glimpse) image files (uncompressed binary files output by the LabView acquisition program used in our lab) you specify only the directory containing the GLIMSE image file.  For example,

    >>foldstruc.gfolder= 'P:\image_data\August_10_2015\b31p46b_074\'
    >>foldstruc.gfolder2= 'P:\image_data\August_10_2015\b31p46c_075\'
    >>foldstruc.gfolder3= 'P:\image_data\August_10_2015\b31p47a_080\'
    >>foldstruc.gfolder4= 'P:\image_data\August_10_2015\b31p47b_081\'
    >>foldstruc.gfolder5= 'P:\image_data\August_10_2015\b31p47b_086\'

Again, note in the above definitions that the first member is NOT numbered (foldstruc.gfolder), but all files past the first member are numbered (foldstruc.gfolder2, etc. and again the program allows you to specify up to 5 GLIMPSE files).  Once started, the imscroll program will allow you to switch between any of the files you have specified using the foldstruc structure.
	
If you have information specifying the stage drift, that may be input as well using

    >>foldstruc.DriftList=driftlist;

The format of the driftlist variable specified above is:

    (image frame number) (delta x increment for that frame) (delta y increment) (time)

so the first few lines of the driftlist matrix might look like:

    >>driftlist(1:5,:)
     	= 1.0000         0         0 	7.8184E7
        2.0000   -0.0056    0.0247		7.8185E7 
        3.0000    0.0112   -0.0279		7.8186E7
        4.0000   -0.0219    0.0125		7.8187E7
        5.0000    0.0833    0.0007		7.8188E7

The ‘time’ column need not be included (it is used in other programs), and in the above example it is written in milliseconds as specified by the clock accessed within LabView.

The program is then started by typing

    >>imscroll(foldstruc)
