Currently there are two ways of instancing objects via Tiled. The first one is creating a simple object and setting its class on ```class``` property (Explained on [Tiled Integration](https://github.com/Lunacore/awesome-libgdx/wiki/Tiled-Integration)). But the issue with this kind of approach is that you don't actually see what is being rendered on the screen.

To help a little bit more on visualizing how things would look like in your game, i managed to create another class called ```TiledImageObject``` wich is an extension of ```GameObject```.

To create a TileImageObject in tiled, you will need a Tileset that carries the images you want to be rendered on screen.

Create a tileset on Tiled, (with a spritesheet, or an image collection, it does't matter) In this tutorial i'm using an image collection for the components of my game (buttons, lasers, and stuff).

![](https://i.imgur.com/A3debdw.png)

Then you can simply put the object in the Scene like that:

![](https://i.imgur.com/5so8Nx5.png)

It will be rendered accordingly:

![](https://i.imgur.com/F5TTR3e.png)

You can rotate, and resize if you want to.

What you can also do is attach a Box2D body to it, so it handles collision. That can be made using tiled's own collision editor!

![](https://i.imgur.com/9aGPBV3.png)

And to inform awesome-libgdx that this actually have a Box2D collison, you simply set the ```type``` of the object to ```object```:

![](https://i.imgur.com/fj1hV4i.png)

In-game:

![](https://i.imgur.com/gRhBKbL.png)

Animations are also supported, using Tiled animation editor:

![](https://i.imgur.com/DY1juDB.png)

![](https://i.imgur.com/sTXwg0N.gif)

To make this object an instance of a class, its the same way as taught in the Tiled Integration. You simply pass the class full name in a property called ```class``` in the object.

The only difference is that when creating the class in the game, it should extend ```TileImageObject``` instead of ```GameObject```

![](https://i.imgur.com/dLd1ZZF.png)

![](https://i.imgur.com/po2zjk5.gif)

You can also override the ```render``` function to do what you want to! Example, set a button animation to open and then closed, and instead of using the animation, you can simply do something like:

![](https://i.imgur.com/wYw3cnb.png)