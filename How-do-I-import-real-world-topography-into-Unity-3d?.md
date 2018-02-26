Buckle your seat-belt. (Incidentally, the Macs in the Department have all the necessary software already on them, I think).

1. You need a digital elevation file (but see postscript below). You can google around for such things, or you can generate from a GIS. But let's say you grab some of the [Shuttle Radar Topography Mission](http://dwtkns.com/srtm/). Behind that link is a globe; each tile is a single TIFF grey-scale image, where black is low and white is high. Download the tile you're interested in. Unzip.

2.  [Install MicroDEM and all of its bits and pieces](https://www.usna.edu/Users/oceano/pguth/website/microdem/microdemdown.htm) (the installer wants a whole bunch of other supporting bits; just say yes. MicroDEM is PC software, but I’ve run it on a Mac within [WineBottler](http://winebottler.kronenberg.org/)). If you are on a Mac trying to do this, [read this](https://thecustomizewindows.com/2013/11/installing-wine-or-winebottler-on-os-x-to-run-windows-programs/). 

3. Open the Tiff file you downloaded. Isolate and crop to the area you're interested in.

![](https://electricarchaeologist.files.wordpress.com/2014/08/microdem.png?w=246&h=300)

4. Convert to greyscale.

![](https://electricarchaeologist.files.wordpress.com/2014/08/microdem2.png?w=300&h=136)

5. Right-click, select legends & marginalia, and deselect everything if necessary.

![](https://electricarchaeologist.files.wordpress.com/2014/08/microdem3.png?w=300&h=246)

6. Go to file, save map as image. Select Geotiff.

Now we're going to follow along with [Nick's blogpost](https://medium.com/@nickfourtimes/using-gimp-heightmaps-in-unity-16160e28ce22)

7. Open [GIMP](https://www.gimp.org/). Open your TIFF file.

![](https://cdn-images-1.medium.com/max/800/1*668zvLjX1ds-T1Q9qviMxA.png)
> First, crop and resize your image — note that your heightmap dimensions must be a power-of-two plus one, or 33x33, 65x65, 129x129, 257x257, 513x513, &c…

8. Export your image. Go to File > Export and select filetype RAW. In the 'name' box, the extension will be `.data`. Change that to `.raw` too. Gimp might flag a warning when you click ok, but you can ignore that. If you forget to change the extension, find the file on your computer and change it manually to .raw.

9. In the pop-up that opens, have the settings like so: 

![](https://cdn-images-1.medium.com/max/600/1*4nNgw8pVj41rRuuBQLQaug.png)

10. In your Unity project, we're going to add a new terrain object from the 'game objects' - 3d object menu.

11. Click on the 'terrain' object in your project's hierarchy. The inspector window for the terrain opens. Click on the gear-wheel icon to get the settings. Scroll down to 'heightmap' and click 'import raw'

12. Select your `.raw` image file. In the dialog that opens, make sure that the `width` and `height` values are set to the dimensions of your image. In the `terrain size` values, x and z are a bit like latitude and longitude; set them at 2000. The Y value is like altitude; set that to 100. 

![](https://cdn-images-1.medium.com/max/800/1*Qw5EKgPfnKADWeI3MT-LNA.png)

13. If you don't like the result - if it feels too cramped, say, re-import and adjust the terrain size values. If there are inexplicable blocks in your heightmap, you might have fiddled with the depth or byte order settings. Don't touch them.

Congratulations: you know have real-world topography in your game. You can add models by just dragging and dropping the obj/mtl/png files into the asset tray at the bottom of your editor.

### Postscript

Say you have a historical map or a sketchmap or a bit of artistic whimsy that you want to pull into Unity3d or some other space like Minecraft as a terrain. [This too is possible; see path two on this post of mine](https://electricarchaeology.ca/2014/08/21/historical-maps-into-minecraft-my-workflow/) which is entirely indebted to the [NYPL historic maps into minecraft](https://github.com/NYPL/historical-minecraft/) work.