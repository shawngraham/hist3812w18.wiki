Buckle your seat-belt. (Incidentally, the Macs in the Department have all the necessary software already on them, I think).

1. You need a digital elevation file. Let's say you grab some of the [Shuttle Radar Topography Mission](http://dwtkns.com/srtm/). Behind that link is a globe; each tile is a single TIFF grey-scale image, where black is low and white is high. Download the tile you're interested in. Unzip.

2.  [Install MicroDEM and all of its bits and pieces](https://www.usna.edu/Users/oceano/pguth/website/microdem/microdemdown.htm) (the installer wants a whole bunch of other supporting bits; just say yes. MicroDEM is PC software, but I’ve run it on a Mac within [WineBottler](http://winebottler.kronenberg.org/)). If you are on a Mac trying to do this, [read this](https://thecustomizewindows.com/2013/11/installing-wine-or-winebottler-on-os-x-to-run-windows-programs/). 

3. ![](https://electricarchaeologist.files.wordpress.com/2014/08/microdem.png?w=246&h=300) Open the Tiff file you downloaded. Isolate and crop to the area you're interested in.

4. ![](https://electricarchaeologist.files.wordpress.com/2014/08/microdem2.png?w=300&h=136) Convert to greyscale.

5. ![](https://electricarchaeologist.files.wordpress.com/2014/08/microdem3.png?w=300&h=246) Right-click, select legends & marginalia, and deselect everything if necessary.

6. Go to file, save map as image. Select Geotiff.

Now we're going to follow along with [Nick's blogpost](https://medium.com/@nickfourtimes/using-gimp-heightmaps-in-unity-16160e28ce22)

7. Open [GIMP](https://www.gimp.org/). Open your TIFF file.
![](https://cdn-images-1.medium.com/max/800/1*668zvLjX1ds-T1Q9qviMxA.png)
> First, crop and resize your image — note that your heightmap dimensions must be a power-of-two plus one, or 33x33, 65x65, 129x129, 257x257, 513x513, &c…

I went with 1025 in my demo.

8. Export your image. Go to File > Export and select filetype RAW. In the 'name' box, the extension will be `.data`. Change that to `.raw` too. Gimp might flag a warning when you click ok, but you can ignore that. If you forget to change the extension, find the file on your computer and change it manually to .raw.

9. In the pop-up that opens, have the settings like so: ![](https://cdn-images-1.medium.com/max/600/1*4nNgw8pVj41rRuuBQLQaug.png)



. In your Unity project, we're going to add a new terrain object from the 'game objects' - 3d object menu.
 