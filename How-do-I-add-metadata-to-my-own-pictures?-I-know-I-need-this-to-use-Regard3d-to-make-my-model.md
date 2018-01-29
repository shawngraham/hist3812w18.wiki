In order to use something like [Regard3d](http://www.regard3d.org/) to build models from _pictures you've taken with your cellphone_, you need to add certain information to

a) the images themselves
b) the database of cameras that Regard3d knows.

**if you've taken pictures with an actual digital camera, chances are that this information is already present and you're good to go** You'll know if you need to add information if you add a picture set to Regard3d and it says 'NA' beside the picture.

## Adding metadata to images
1. Go to [https://www.sno.phy.queensu.ca/~phil/exiftool/index.html](https://www.sno.phy.queensu.ca/~phil/exiftool/index.html) and download the version of the Exiftool appropriate to your computer. 

**Windows users** you need to fully extract the tool from the zipped download. **THEN** you need to rename the file to just `exiftool.exe`. When you extract it, the tool name is `exiftool(-k).exe`. Delete the `(-k)` in the file name. 
You need to add data about the camera make, camera model, and focal length to the image files themselves **Move** the file `exiftool.exe` to the folder where your images are.

**Mac users** Unzip if you need to, double click on the dmg file, follow the prompts. You're good to go.

2. Navigate to where your images are store. Windows users, search your machine for `command prompt`. Mac users, search your machine for `terminal`. Run that program. This opens up a window where you can type commands into your computer. You use the `cd` command to 'change directories', followed by the exact location (path) of your images. It'll probably look something like `cd c:\users\yourname\documents\myimages`.  When you're in the location, `dir` will show you everything in that director. Mac users, the command `ls` will list the directory contents. Make sure you're in the right location, (and windows users, that `exiftool.exe` is in that directory).

3. The following commands will add the required metadata to your images. Note that each command is saying, in effect, `exiftool, change the following metadata field to this new setting for the following image`. the `*.jpeg` means, every single jpeg in this folder. NB if your files end with .jpg, you'd use `.jpg`, right?

```exiftool -FocalLength="3.97" *.jpeg``` . <- sets the focal length of your image at 3.97 mm. You should search for your cellphone make online to see if you can find the actual measurement. If you can't find it, 3.97 is probably close enough.

```exiftool -Make="CameraMake" *.jpeg``` <- you can use whatever value you want instead of `CameraMake`. E.g., `myphone` works.

```exiftool -Model="CameraModel" *.jpeg``` <- you can use whatever value you want.  

If all goes according to plan, the computer will report the number of images modified. Exiftool also makes a copy of your images with the new file extension, `.jpeg_original` so that if something goes wrong, you can delete the new files and restore the old ones by changing their file names (eg, remove `_original` from the name).

4. Regard3d looks for that metadata. In about 30 minutes I'll finish writing this final step.
