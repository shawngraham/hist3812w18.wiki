The .obj file is a text file that specifies the geometry of your object. It includes the following information :

+ A number of points in 3D space (called vertices)
+ Information on how these points connect to each other to form triangles (called faces)
+ Information on how to draw the 3D model (that means: colours, images to be used, etc. This is summarised in the term material)   - ["what is an obj file"](https://spaces.archilogic.com/blog/what-is-an-obj-file)

Thus, the file contains the coordinates for each vertice, and the description of the connections that form the triangles (or mesh). All of this can be read by you or I by opening it in a text editor like [Sublime](https://www.sublimetext.com/) or [Atom](https://atom.io/). 

There are a variety of ways one could try to turn this information into sound. A general tutorial on sonification may be found [at the programming historian](https://programminghistorian.org/lessons/sonification). I would suggest that the easiest way to start might be to extract the first few lines of vertices, and the corresponding lines of faces, into two separate text files, and then sonify that. Let me walk you through it.

I download the model of the Queen from the [Lewes Chessset](https://sketchfab.com/models/af096aa7ca934f84b6d64c89a8e312d4), and open the .obj file in sublime. This is what I see:

```
mtllib queen.mtl
usemtl queen
v 0.283188 0.829247 6.381368
v 0.283119 0.831660 6.382035
v 0.282332 0.826812 6.381328
v 0.268454 0.971545 6.412845
v 0.284053 0.826940 6.380407
v 0.266513 0.971443 6.413640
```


The first two lines are calling the `queen.mtl` file, which tells a program like Meshlab where and how to find the textures for the model. We can ignore them.

Now, a simple way to sonify data is to 'parameter map' the values against the 88 key piano keyboard - that is, you're scaling your lowest value to 1 and your highest value to 88. And three values can make a chord... So let's rearrange that data so that instead of three columns we have three rows, and put commas in:

```
0.283188,0.283119,0.282332,0.268454,0.284053,0.266513
0.829247,0.831660,0.826812,0.971545,0.826940,0.971443
6.381368,6.382035,6.381328,6.412845,6.380407,6.413640
```
This is the data we're going to enter into [MusicAlgorithms](http://www.musicalgorithms.org/3.2/), a web-based tool for turning data into music. Open that site in a new window. Under 'number of voices' select 3. 

Click on 'pitch input'. There are three boxes. Click the wrench icon on the first box. In the pop up, delete the existing data and put in your first line of data. The click the 'decimals' button. Hit the 'round' button. All your values change to zero! Paste your data in again, and move the decimal so that `0.283188` becomes `28`. Do this for all your values for that first line: ```28.3188,28.3119,28.2332,26.8454,28.4053,26.6513``` . Hit the 'round' button. Hit 'apply'. Voice 1 now has ```28,28,28,27,28,27``` in it.

Do the same for the next two voices. 

Then, click along the top of the menu bar (next item: pitch mapping) and play with the different options. Go along the top until you get to 'play'. At that point, you can download your sound as a .midi file. You can further manipulate this file with something like GarageBand or [Audacity](https://sourceforge.net/projects/audacity/).

Congratulations! You've turned a physical object, via photogrammetry and sonified parameter mapping, into sound... 

Now, is it _interesting_ music? You might want to grab data from a variety of points within the .obj file; in a way, these points all exist at time1 - the instant the computer draws them all together. Turning them into sound adds history to them again, unfurling the structure of the object as you listen... so who's to say it's wrong to jump around and grab the bits that sound most interesting, patching them together?

**pro tip**: grab as much of the values as you want and paste into a new file. Search and replace for one space, replacing with a comma. Save as a .csv file. Then open in excel; you can grab an entire column, paste it into a new text file, and paste commas where line breaks used to be. Then copy and paste into musicalgorithms.