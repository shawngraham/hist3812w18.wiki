It is important to consider _why_ a person should use their phone to find your digital content in the physical world. A strong story can help with this - reimagine the phone as a ghost detector, and suddenly you've given your player a reason to peer through its magic window into the adjacent dimensions.

[HP Reveal (formerly Aurasma)](https://studio.hpreveal.com/landing) has an editor that lets you tie images, videos, and 3d objects to 'trigger images' - the user holds the phone over the trigger, and your content is overlaid. HP bought Aurasma in the hopes, I suspect, of making money through marketing. This may or may not affect your experience. I know it has made the help files a bit more difficult to navigate, but [start here](https://aurasma.zendesk.com/hc/en-us/articles/206276145-New-to-HP-Reveal-Getting-started-and-first-steps-) and look through the related articles. Also, search for 'hp reveal tutorial' or 'aurasma tutorial' for videos; their are many.

If you are more comfortable working with game editors, the Unity 3d engine has very powerful augmented reality (and VR) abilities baked in. This [article](https://library.vuforia.com/articles/Training/getting-started-with-vuforia-in-unity.html) will help you get started. I built the [Diary in the Attic](https://electricarchaeology.ca/2015/07/16/the-diary-in-the-attic/) using Unity. See also [this video](https://www.youtube.com/watch?v=MtiUx_szKbI).

**A word on 3d models in HP Reveal**

Unhelpfully, HP Reveal does not take the .obj files that we have been working with so far. Instead, you will have to convert your .obj to the Collada **.dae** format. You can do this by opening your model in [Meshlab](http://www.meshlab.net/) and then exporting it to the .dae specification.

Next, you have to create a particular kind of zip file called a **.tar** file. Windows users will need [7zip](http://www.7-zip.org/download.html) to do that. Mac users can use the `tar` command in the terminal ([this](https://www.lifewire.com/tar-file-2622386) might help).

```
A ‘.tar’ file must contain the following:

.dae file (exported scene/model using OpenCollada or Collada exporter).
.png textures file(s).
.png thumbnail image (256x256 pixels) must be named ‘thumbnail’.

```

See this [help file](https://aurasma.zendesk.com/hc/en-us/articles/206382776-3D-Overlay-Specifications-formerly-3D-Guidelines-) from HP Reveal for more.
