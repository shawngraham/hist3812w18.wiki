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

