In order to use something like [Regard3d](http://www.regard3d.org/) to build models from _pictures you've taken with your cellphone_, you need to add certain information to

a) the images themselves
b) the database of cameras that Regard3d knows.

**if you've taken pictures with an actual digital camera, chances are that this information is already present and you're good to go** You'll know if you need to add information if you add a picture set to Regard3d and it says 'NA' beside the picture.

## Adding metadata to images
1. Go to [https://www.sno.phy.queensu.ca/~phil/exiftool/index.html](https://www.sno.phy.queensu.ca/~phil/exiftool/index.html) and download the version of the Exiftool appropriate to your computer. 
 - **Windows users** you need to fully extract the tool from the zipped download. **THEN** you need to rename the file to just `exiftool.exe`. When you extract it, the tool name is `exiftool(-k).exe`. Delete the `(-k)` in the file name. 
 - You need to add data about the camera make, camera model, and focal length to the image files themselves -
 - **Move** the file `exiftool.exe` to the folder where your images are.
 - **Mac users** Unzip if you need to, double click on the dmg file, follow the prompts. You're good to go.

2. Navigate to where your images are store. Windows users, search your machine for `command prompt`. Mac users, search your machine for `terminal`. Run that program. This opens up a window where you can type commands into your computer. You use the `cd` command to 'change directories', followed by the exact location (path) of your images. On a PC it'll probably look something like `cd c:\users\yourname\documents\myimages`.  When you're in the location, `dir` will show you everything in that director. Mac users, the command `ls` will list the directory contents. Make sure you're in the right location, (and windows users, that `exiftool.exe` is in that directory).

3. The following commands will add the required metadata to your images. Note that each command is saying, in effect, exiftool, change the following metadata field to this new setting for the following image. the `*.jpeg` means, every single jpeg in this folder. **NB** if your files end with .jpg, you'd use `.jpg`, right?
 - ```exiftool -FocalLength="3.97" *.jpeg``` . <- sets the focal length of your image at 3.97 mm. You should search for your cellphone make online to see if you can find the actual measurement. If you can't find it, 3.97 is probably close enough.
 - ```exiftool -Make="CameraMake" *.jpeg``` <- you can use whatever value you want instead of `CameraMake`. E.g., `myphone` works.
 - ```exiftool -Model="CameraModel" *.jpeg``` <- you can use whatever value you want.  
 - If all goes according to plan, the computer will report the number of images modified. Exiftool also makes a copy of your images with the new file extension, `.jpeg_original` so that if something goes wrong, you can delete the new files and restore the old ones by changing their file names (eg, remove `_original` from the name).

4. Regard3d looks for that metadata in order to do the calculations that generate the point cloud from which the model is created. It needs the focal length, and it needs the size of the image sensor to work. It reads the metadata on make and model and compares it against a database of cameras to get the size of the image sensor plate. Oddly enough, this information is **not** encoded in the image metadata, which is why we need the database. This database is just a text file that uses commas to delimit the fields of information. The pattern looks like this: ```make;model;width-in-mm```. EG: `Canon;Canon-sure-shot;6`. So, we find that file, and we add that information at the end of it.
 - **windows users** This information will be at this location: ```C:\Users\[User name]\AppData\Local\Regard3D``` eg, on my PC: ```C:\Users\ShawnGraham\AppData\Local\Regard3D```, and is in the file "sensor_database.csv".
 - ***mac users** Open your finder, and hit shift+command+g and go to `/Applications/Regard3D.app/Contents/Resources`
 - Do not open `sensor_database.csv` with Excel; Excel will add hidden characters and screw everything up. Instead, you need a proper text editor to work with the file (notepad or wordpad are not useful here). One good option is [Sublime Text](https://www.sublimetext.com/). Download, install, and use it to open `sensor_database.csv`
 - Add whatever you put in for camera make and camera model (back in step 3) *exactly* - uppercase/lowercase matters. You can search to find the size of the image sensor for your cell phone camera. Use that info if you can find it; otherwise 6 mm is probably pretty close.
- ```ShawnsPhone;LG3;6```
- Save.

Now you can open Regard3d, 'add a picture set', select these images, and Regard3d will have all of the necessary metadata with which to work.