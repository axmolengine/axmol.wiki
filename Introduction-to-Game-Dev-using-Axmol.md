# Index

*NOTE: This is a work in progress*      

[**Introduction: So, you want to make a game?**](https://github.com/axmolengine/axmol/wiki/Introduction-to-Game-Dev-using-Axmol#so-you-want-to-make-a-game)   
> [What makes up a game](https://github.com/axmolengine/axmol/wiki/Introduction-to-Game-Dev-using-Axmol#what-makes-up-a-game)   
> [What is the Axmol game engine?](https://github.com/axmolengine/axmol/wiki/Introduction-to-Game-Dev-using-Axmol/#what-is-the-axmol-game-engine)   
> [The basics](https://github.com/axmolengine/axmol/wiki/Introduction-to-Game-Dev-using-Axmol#the-basics)   
> [How Axmol helps you](https://github.com/axmolengine/axmol/wiki/Introduction-to-Game-Dev-using-Axmol/#how-axmol-helps-you)  
> > [Getting started](https://github.com/axmolengine/axmol/wiki/Introduction-to-Game-Dev-using-Axmol#getting-started)   
> > [Project folder structure](https://github.com/axmolengine/axmol/wiki/Introduction-to-Game-Dev-using-Axmol/#project-folder-structure)

[**Building blocks: Details, details, details**](https://github.com/axmolengine/axmol/wiki/Introduction-to-Game-Dev-using-Axmol#details-details-details) 
> [Node](https://github.com/axmolengine/axmol/wiki/Introduction-to-Game-Dev-using-Axmol#node)     
> [Scene](https://github.com/axmolengine/axmol/wiki/Introduction-to-Game-Dev-using-Axmol#scene)     
> [Scene Graph](https://github.com/axmolengine/axmol/wiki/Introduction-to-Game-Dev-using-Axmol#scene-graph)        
> [Sprites](https://github.com/axmolengine/axmol/wiki/Introduction-to-Game-Dev-using-Axmol#sprites)
> > [Creating a sprite](https://github.com/axmolengine/axmol/wiki/Introduction-to-Game-Dev-using-Axmol#creating-a-sprite)   
> > [Sprite sheets](https://github.com/axmolengine/axmol/wiki/Introduction-to-Game-Dev-using-Axmol/#sprite-sheets)    
> > [Modifying sprites](https://github.com/axmolengine/axmol/wiki/Introduction-to-Game-Dev-using-Axmol/#modifying-sprites)

> [DrawNodes](https://github.com/axmolengine/axmol/wiki/Introduction-to-Game-Dev-using-Axmol#DrawNodes)
> > [Drawing primitives](https://github.com/axmolengine/axmol/wiki/Introduction-to-Game-Dev-using-Axmol#drawing-primitives)    
 
> [UI Nodes](https://github.com/axmolengine/axmol/wiki/Introduction-to-Game-Dev-using-Axmol/#ui-nodes)        
> > [Labels](https://github.com/axmolengine/axmol/wiki/Introduction-to-Game-Dev-using-Axmol/#label)   
> > [Scale9Sprite](https://github.com/axmolengine/axmol/wiki/Introduction-to-Game-Dev-using-Axmol/#Scale9Sprite)      
> > [EditBox](https://github.com/axmolengine/axmol/wiki/Introduction-to-Game-Dev-using-Axmol/#EditBox)       
> > [Other UI nodes](https://github.com/axmolengine/axmol/wiki/Introduction-to-Game-Dev-using-Axmol/#other-ui-nodes)     

> [Other Nodes](https://github.com/axmolengine/axmol/wiki/Introduction-to-Game-Dev-using-Axmol/#other-nodes)   
> > [Particles](https://github.com/axmolengine/axmol/wiki/Introduction-to-Game-Dev-using-Axmol/#particles)      
> > [Tiled](https://github.com/axmolengine/axmol/wiki/Introduction-to-Game-Dev-using-Axmol/#tiled)   
> > [MediaPlayer](https://github.com/axmolengine/axmol/wiki/Introduction-to-Game-Dev-using-Axmol/#mediaplayer)      

[**Actions: adding movement**](https://github.com/axmolengine/axmol/wiki/Introduction-to-Game-Dev-using-Axmol/#actions-adding-movement)
> [Grouping actions](https://github.com/axmolengine/axmol/wiki/Introduction-to-Game-Dev-using-Axmol/#grouping-actions)      
> [Easings](https://github.com/axmolengine/axmol/wiki/Introduction-to-Game-Dev-using-Axmol/#easings)   
> [Speed](https://github.com/axmolengine/axmol/wiki/Introduction-to-Game-Dev-using-Axmol/#speed)   
  
[**Event System**](https://github.com/axmolengine/axmol/wiki/Introduction-to-Game-Dev-using-Axmol#event-system)  
> [Dispatching a custom event](https://github.com/axmolengine/axmol/wiki/Introduction-to-Game-Dev-using-Axmol/#dispatching-a-custom-event)       
> [Types of event listeners](https://github.com/axmolengine/axmol/wiki/Introduction-to-Game-Dev-using-Axmol/#types-of-event-listeners)             

[**Adding audio**](https://github.com/axmolengine/axmol/wiki/Introduction-to-Game-Dev-using-Axmol#adding-audio)       
> [AudioEngine](https://github.com/axmolengine/axmol/wiki/Introduction-to-Game-Dev-using-Axmol/#audioengine)     


# So, you want to make a game?

Perhaps you are here because you have a great idea for a game, or you're interested in learning something about game development, or some other reason that is equally as important.

No matter what your reasons are, it helps to keep a few things in mind:

* Have a somewhat clear goal of what it is you want to achieve; jumping in without having a destination in mind will work against you, bringing much frustration and wasted time with it.

* Avoid overwhelming yourself trying to do everything at once.  Have a big idea? Great! Now split it into smaller, more manageable, pieces. Not sure how? That's fine, hopefully by the end of this guide you will have a better idea on how to do this.

* Avoid focusing too much on doing things the "best way"; there are a multitude of ways to get things done, some better than others, but they don't matter, at least not at the start.  _Just a tip: get things working in any way you can, and then when you're finally playing your game, and satisfied that it looks and plays as you want it to, then you can go back and improve the bits and pieces if you absolutely need to._

## What makes up a game?

A game is made up of many individual parts, all working in sync to showcase your vision.  Those parts may include the functionality such as displaying images, playing animations, playing sound effects and music, handling things bouncing into each other (physics!), and processing input from the player (keyboard, mouse, controller etc.).

In order to bring your vision to life, at least in a reasonable timeframe, you would not want to create all those parts from scratch; why re-invent the wheel when one exists to the job, and to do it well.  This is where the game engine fits in, providing the necessary parts, or building blocks, that do much of the heavy lifting for you, and all you need to do as the developer is to connect the parts together, and direct them to do what you need them to.  It almost seems so simple, doesn't it? It can be, but let us not get ahead of ourselves, just yet.

There may be many reasons to choose one game engine over another, but since you are reading through the Axmol documentation, we will focus on this game engine. ;-)

## What is the Axmol game engine?

From the description on the front page of the repository, which you may have already come across: _"Axmol Engine is an open-source, C++ multi-platform engine designed for mobile devices, desktop, and Xbox, well-suited for 2D game development. It was launched in November 2019 as a fork of Cocos2d-x v4.0."_

Let's focus on the first sentence of that description, and what it means for you:

* **Open source**: This engine is under the MIT license, meaning you can do almost anything with it, and there will be no royalties or payment required to use this engine in your projects.  Please do read through the [MIT license]( https://github.com/axmolengine/axmol?tab=MIT-1-ov-file#readme) (don't worry, it's not a long read).

* **C++**: This is the programming language the engine is written in.  Since you're here, the assumption is that you are familiar with C++ to some degree. If you're not familiar with C++, that is OK, it just means you have a bit of work to do (C++ is great, really!).  Projects using this engine typically use the C++ language as well, but this engine does support another language, being the LUA scripting language, if that is your preference.  An understanding of C++ is always beneficial, since it will allow you to understand the deep, dark, inner workings of the engine… I joke, it's not at all gloomy in there, and while you definitely do not need to know how it all works, it will help you immensely if you do get to know what makes the game engine tick.

* **Multi-platform**: Axmol supports many platforms, such as iOS, Android, MacOS, Windows, Xbox etc... What does this mean for you? Well, imagine writing your code once, and having it run on all platforms; that is exactly what it means.  Note that while the majority of the code that forms a game will work on all the supported platforms, there are differences in those platforms that would require the developer to write code specific to those platforms; from personal experience, 99+% of the code is common for all platforms, and less than 1% is platform-specific, so nothing to be concerned about.

* **2D game development**: This engine is optimized for 2D games, but it also has support for 3D (although that is not the main focus of the engine at this point in time).  You can also have a mix of 2D and 3D if the game idea you have requires that.

Now, on to the second sentence in the description, which means exactly what it states, being that Axmol is a fork of Cocos2d-x v4.0 game engine.  

Cocos2d-x, which was a great game engine, no longer seems to be actively supported (since 2019), and since many developers relied on it for their projects, it was unfortunate (or fortunate!) that we are where we are today.  Axmol was brought to life by @halx99 in 2019, and from that point on, it has been continuously improved and supported, which is perhaps why more and more developers have been choosing Axmol for their new projects, or a place to migrate their existing Cocos2d-x projects to.  

While Axmol came from Cocos2d-x, it has diverged to be something more; much of the API is compatible between both engines, but there are differences and newer features in Axmol, which only serve to make it an even greater choice for game projects.

## The basics

We will be focusing on 2D game development, so with that in mind, what are the most common parts that make up a 2D game?

* **Scene**: Imaging the scene as a stage in a theatre, and on that stage, you would have your props, and the actors. The props may be interactive, and the actors may be moving around performing their roles (visually and audibly), so we need some way to represent those props and actors, and their behaviour on the stage… 

* **Sprite**: This is an object that you will be making the most use of in your game.  The sprite is used to display something on the screen. It can be a static image, or it can be a series of images (frames) in sequential order, which we can refer to as an animation; there are other ways to animate graphics, but that's a topic for later.  Going back to our "stage", think of object on the stage, be it a prop or an actor, being represented by their own sprite, which you can animate and move around in the scene (ie. an actor jumping and down, all while waving their arms around!).

* **Sound**: Let's say you want to hear the actors on your stage, so how do we achieve that? Well, play an audio track! Yes, it's that simple.  Of course, it is up to you to decide when to play the sound, but it really is that simple.  If you need to play music, then, guess what, play that music! Just imagine the amazing atmosphere you can create by having the right mix of music and sounds effects playing at the same time! We will cover the "how-to" in more detail later.  

* **Physics**: It wouldn't be much fun if the actors on your stage would try walk around, only to fall through the floor! No, we can't have that (unless it's a feature in your game!). So, what can we do about it? Quick answer: Physics! (well, kind of).  You don't need knowledge of physics, but we do need a way to utilize it for our purposes, such as in detecting when objects (such as sprites) collide, and have those objects react to that accordingly.  Luckily, some very smart people out there who know a thing or two about physics have done the work for us, and all of that is available in Axmol, giving us all the wonderful functionality we need.

* **Input**: Your game would need some way to be controlled by the player.  This can be from a keyboard, mouse, gaming controller etc...  This is perhaps the easiest part of the process, since a game engine would provide you with the functionality you need to receive this input, and carry out an action accordingly.  There really isn't much to it!

You may have other requirements for your game, ones which may require an understanding of more advanced topics, such as networking (connecting multiple players together) and shaders (adding fancy visual effects).  Don't stress about needing to know these things, because as with everything, you will know when you need them, and it would just be a simple task of investing a bit of time in learning them (from the gazillion sources available to you on the internet).  Also, just for your information, these and most other topics covered here are not restricted to Axmol, so any guides available for any game engine would give you some insight on how things work.

## How Axmol helps you

The Axmol game engine provides all the basics and more to help you get started with your game.  It takes care of much of the work for you, and all you would need to do is provide the "glue" that connects all the game building blocks together. For example, your game would receive input from the player, and based on that input, you would direct the player object (such as the sprite) to move in a certain direction.  

### Getting started

There are several ways to install Axmol, with the most up-to-date information being available in the [DevSetup](https://github.com/axmolengine/axmol/blob/dev/docs/DevSetup.md) guide.

This guide assumes your development environment is Windows, using Visual Studio 2022 and C++ as our chosen development language.  If you are using MacOS, then simply swap out any platform specific console commands for the MacOS equivalents.

Once Axmol is installed and setup correctly, we should now be able to create a new project using the `axmol` command available to us.  The project will be created based on a default template, which exists in the `{axmol}/templates/` path, in case you are curious and want to check it out. Avoid modifying anything in the template folder, or in fact any other folder within the axmol engine path (unless you know exactly what you're doing).  Any modifications you want to make to the project files should be done to your own generated project, and not to the default template.

To create a new project, run the following command in a Powershell window:

`axmol new -p org.axmol.mygame -d . -l cpp mygame`

This command utilizes the `axmol` script to generate a new project with the folder name "mygame", in the C++ language (via `-l cpp`).  The `-p` is the package name for the project, which you must provide, and would typically be in [reverse domain notation](https://en.wikipedia.org/wiki/Reverse_domain_name_notation), but you can set it to anything you want.

Navigate into the `mygame` folder that is created.

Now, let's create the build files for this project, once again using the `axmol` script, but this time passing the `build` switch to it. 

`axmol build -p win32 -c`

The `axmol build` tells the script that we want to run the build command.  The `-p` switch indicates which platform we wish to target for our project, so in this case `win32` means it will be a Windows native project, and by default, it will be using the x64 architecture (64bit).  The `-c` at the end indicates that all we want the build command to do is to generate the Visual Studio project and solution files.  If you leave out the `-c`, then the `axmol build` command will actually attempt to compile your project via the console.  The DevSetup guide linked above has more information regarding the meaning of these switches and many others you can use for the `axmol` script.

The command will generate a folder named "build" inside the root path of the "mygame" folder, as you can see in this screenshot:

![image](https://github.com/user-attachments/assets/36ba6d4c-711f-408d-9643-9f5a6dd227b0)

So, open up the generated "mygame.sln" solution in Visual Studio.

Before we do anything else, let us test this new project to make sure it builds and runs successfully in Visual Studio.  This is usually done via the F5 shortcut (unless you have remapped the command to a different key).  If everything builds successfully, then you should end up with the following window:

![image](https://github.com/user-attachments/assets/ec012caa-5ef1-4e18-afea-7c80f04612b0)

### Project folder structure

The default folders created when a new project is created via the `axmol new` command will look something like this:

![image](https://github.com/user-attachments/assets/07c3a3b2-6892-4a5e-a147-6cd4dd8030fb)

The default location of all source code is the `{project}/Source` folder, where you will find the initial generated source files:

![image](https://github.com/user-attachments/assets/9078766b-ecce-4b93-86fd-751608bd85c1)

How you structure your source code is up to you, but if you're just starting out, then keep all source code in this folder (or in sub-folders of `Source`).  _Note, while sub-folders of `Source/` can be any name you want, there is one name you should not use unless you have a specific purpose to use it, and that is `shaders`.  The `Source/shaders/` folder is reserved for custom shaders that you may want to add to your game, and if you do not know what shaders are just yet, then that is OK, it is not something you need to know in order to start developing a game._

The default location for all assets (graphics, sounds, fonts etc.) that your project uses should be placed in the `{project}/Content/` folder.  For a new project, this is what it looks like:

![image](https://github.com/user-attachments/assets/f14feb4b-c03b-406b-9191-03cfa1d37dbf)

There are platform specific folders that are in the project, which are there for the purpose of supporting specific target platforms, such as iOS, Android, Windows etc. etc... These folders contain code and resources that you may need to modify for the specific needs of your project, but avoid deleting these folders (unless you know what you're doing!):

![image](https://github.com/user-attachments/assets/4be049fc-5d78-434c-92ba-06f837b9760d)

Lastly, one of the most important files is the `{project}/CMakeLists.txt` file.  Any configuration changes related to your project would be added to this file:

![image](https://github.com/user-attachments/assets/912148a0-815f-4bfa-b053-e540a2e87d70)

Axmol utilizes [CMake](https://en.wikipedia.org/wiki/CMake) to generate the project files for each supported development environment, such as for Microsoft Visual Studio, Apple Xcode, Android Studio etc. etc... The `CMakeLists.txt` file is at the heart of that, as it contains all the configuration settings that CMake will use in order to correctly generate the project build files. 

If your knowledge of CMake is limited, then do spend some time learning it as you work on your project, because it is important to know.  You don't need to know everything about it, but enough to be comfortable in setting up your project based on your requirements.

# Details, Details, Details

At some point you may want to dive in to learn more about the bits and pieces you can use to build up your game.  This section will give you more insight into these building blocks, and if ever you want to know even more, well the source code for this engine is right at your fingertips, so don't be afraid to take a look at how these building blocks work, and what you can do with them.

## Node

Before we get started with the details of typical objects you would use in your game, let us touch on what a `Node` is.  

A `Node` is a type of object that can be added to a scene.  On its own, a node does not do much, not even displaying anything on the screen.  Its purpose is to implement the common properties and functionality used in all types of nodes that inherit from it, such as the position, rotation, and scale of a objects on the screen.  

In case it is not already obvious, `Scene` and `Sprite` are both types of nodes, inheriting the same functionality from `Node`, and both adding their own unique functionality on top depending on their specific requirements and features. The concept of inheritance is outside the scope of this guide, and something related to object-oriented programming languages such as C++, so if you're not sure how this works, and would like to know more, then a quick internet search for "C++ inheritance" may help point you in the right direction.  

## Scene

As mentioned earlier, the scene is like a stage where everything takes place.  Something important to keep in mind is that there can only be one scene active at any time. 

The basic scene in Axmol is named `Scene`.  On its own it isn't really useful, since it simply exists to provide the base functionality of a scene.  To make use of it, we would need to create our own type of scene, and inherit the functionality from the existing `Scene` type.  You can see an example of this when a new project is created in Axmol, where a default scene is created for you, named `MainScene`.  `MainScene` is a sub-class of `Scene`, and simply expands on `Scene` by building up the objects that belong in that scene (such as the sprites and menu items).

When node objects are created, we can add them to the scene, and the scene then manages those nodes.  This forms a sort of tree of nodes, often referred to as a "2D Scene Graph", with the root being the scene, and the branches and leaves being the child nodes in that scene. Generally, any node can have its own children, so for example, a sprite can have many child sprites of its own.  This is important to know, because it allows certain features and functionality that you are more than likely to make use of in your game.  We will expand on what that functionality is a bit later.

Adding objects to the any node is accomplished via one of the `addChild()` API methods that belong to the `Node` type, and since a `Scene` inherits from `Node`, then these methods exist in the `Scene` too. 

For a 2D game, the order in which we add objects to the scene matters, since it will dictate the order of visibility (local z-order) of those objects in the scene.  The `addChild()` methods also support explicitly setting the order of the objects in the scene, something which you may want to do if you need certain objects displayed in front or behind others.  The default z-order starts at 0, and objects can be below 0, at 0, or above 0, depending on how you want to order them.

Examples:
```
// The following adds a previously created sprite displaying a background image, named backgroundSprite, at local z order of -10
scene->addChild(backgroundSprite, -10);

// The following does not explicitly set a local Z order for the sprite, then by default it will be 0. 
scene->addChild(boxSprite);

// Objects at a higher Z value will be displayed on top of objects with lower Z values.
Scene->addChild(playerSprite, 20);
```
Note that if more than one sprite is at the same Z value, then display order is based on the order of adding them to the scene, with the newest being on top, and the oldest being at the bottom.

The coordinate system in a scene is based on `x,y` of `0,0`, being in the bottom left corner of the view, so maximum x and y coordinates would be at the top right corner of the view.

When displaying objects, the position is *always* relative to the parent of that object.  If sprites are added as children of a scene, then their position is relative to that scene.

## Scene Graph

The scene graph mentioned earlier can be thought of as a tree of nodes, starting at the root node, which would be a `Scene` object. Refer to the diagram below on what a possible scene graph may look like:

![image](https://github.com/user-attachments/assets/bc820004-058a-4337-9165-01febaeb3d77)

In the scene graph image above, the root node would be **F** (our scene).  Root node **F** has 2 child objects, being **B** and **G**, and those nodes also have their children as well.  **B** has children **A** and **D**, while **G** has a single child **I**, and so on and so forth.  

Now, to render these nodes in the correct order, the renderer would need to first sort these nodes by their local Z order values, and then use a form of [tree traversal](https://en.wikipedia.org/wiki/Tree_traversal).  The specific technique used in Axmol for this purpose is [in-order](https://en.wikipedia.org/wiki/Tree_traversal#In-order,_LNR) traversal.

In-order traversal processes the nodes from the left-hand side of the tree, then the root node, then the right hand side of the tree.  So, if we think about the previous example above where we add child nodes to a scene, the nodes with the lowest value will be on the left side, and the child nodes with the highest values will be on the right side.

How does the in-order traversal impact what you see on the screen? Well, this can be easily understood if you grab a piece of paper, and cut it into 9 pieces of random sizes (this is important!), to represent nodes **A, B, C, D, E, F, G, H and I**. Don't forget to write down one of those letters on each of the 9 pieces of paper. 

The next step is to traverse the tree in the diagram above (also known as **walking the tree**), stacking the pieces of paper based on the **in-order** traversal. The correct in-order transversal is **A, B, C, D, E, F, G, H, I** (letters facing upwards), from bottom to top. So, the piece of paper with **A** would be at the bottom of the pile, while the **I** piece would be at the top of the pile.  

Finally, imagine that each piece of paper represents a different sprite on your screen (note, yes root node **F** is a scene, but for the sake of this example, assume it is a sprite).  Pick up that pile of paper, keeping the order as it is, and with the letters facing you, place it directly on your computer screen; this would represent how you would see the sprites, which would be **I** first, and if sprite **H** is large enough to not be hidden by sprite **I**, then you would see some of it too, then some of **G**, then **F** etc. etc., all the way back to the last sprite, **A**.

## Sprites

The ubiquitous objects that are the core of every game.  As we touched on earlier, a **Sprite** is a game object that allows you to display an image, but as you may have guessed, that isn't all we can do with it.  What it also allows you to do is to adjust certain properties of that object, such as the position, rotation, scale, color tint, etc... You can also have that sprite animate, in the simplest form by simply providing the sprite with a sequence of images (frames) that it loops through.

Sprites would typically use image files in the PNG and JPG formats.  If you require transparency in your images, then you would use PNG, since the JPG format does not support transparency.

### Creating a sprite

 The simplest way to create a sprite based on a simple image is to call the following:
 
`auto mySprite = Sprite::create("image.png");`

This loads an image file named "image.png", and creates a sprite from it. We are not actually doing anything with the sprite at the moment, since we're just creating it. To actually display it on the screen, you would need to add this sprite object to your scene, setting its position. For example:

```
auto mySprite = Sprite::create("image.png");
scene->addChild(mySprite);
mySprite->setPosition(Vec2(100, 100)); // Add the sprite at x,y coordinate of 100, 100
```
Note that it's possible to set the position before or after adding the sprite to the scene.

### Sprite sheets

Sprites may also be created from a small slice of a larger image, which we refer to as a [sprite sheet or texture atlas](https://en.wikipedia.org/wiki/Texture_atlas).  This larger image contains many individual images on it, and there are several benefits to using this method of creating sprites.  Without getting into too much detail, some of the benefits include improved performance by reducing the work required to draw graphics on the screen, as well as saving memory.  If you are interested in learning more about this topic, please check [this wiki entry]( https://github.com/axmolengine/axmol/wiki/Sprite-Sheets-Tools-and-Formats).

### Modifying sprites

Of course, once you place a sprite on the screen, you might want to make it bigger or smaller, give it an angle, or adjust its transparency. Again, it doesn't matter if you modify the sprite before or after adding it to the scene.

```
mySprite->setScale(0.5);    // Scales the sprite to half the size
mySprite->setOpacity(128);  // Set the opacity of the sprite, 0 is transparent, 255 is opaque
mySprite->setRotation(90);  // Rotates the sprite 90 degrees
// Etc
```
A full list can be found in the [API documentation](https://axmol.dev/manual/latest/da/d34/classax_1_1_sprite.html).

## DrawNodes
Apart from sprites, another way to draw elements on the screen is by using lines and shapes like circles, triangles, or other polygons. For this, Axmol provides **DrawNodes**. These shapes can be filled with solid colors without the need for textures. DrawNodes are often used as placeholders for debugging or as temporary game elements before adding the final sprites.

Here is an example of how to draw a circle:
```
auto circle = DrawNode::create();

circle->drawCircle(Vec2(150, 150), 50, 0, 50, false, Color4F::RED);
// Position, radius, angle, segments, drawLineToCenter, color

this->addChild(circle);

```
### Drawing primitives

Here a list of some primitives you can use:

- `drawDot`: draws a dot
- `drawLine`: draws a line     
- `drawRect`: draws a rectangle   
- `drawCircle`: draws a circle     
- `drawTriangle`: draws a triangle     
- `drawPolygon`: draws a polygon     
    
Filled:
- `drawSolidRect`: draws a solid rectangle
- `drawSolidCircle`: draws a solid circle     
- `drawSolidTriangle`: draws a solid triangle          
- `drawSolidPolygon`: draws a solid polygon

Paths: 
- `drawQuadBezier`: draws a quad bezier path. 
- `drawCubicBezier`: draws a cubic bezier path
- `drawCardinalSpline`: draws a cardinal spline path
- `drawCatmullRom`: draws a catmul rom path

Forms:
- `drawPie`: draws a pie/arc
- `drawStar`: draws a star
- `drawSolidStar`: draws a solid star

The full list can be found in the [API documentation](https://axmol.dev/manual/latest/dc/da6/classax_1_1_draw_node.html).


### Tricks 'n' Tips for DrawNode

#### Using different thickness on the same DrawNode object:
You have to change the "draw behaviour" to  drawing all with polygons and YOU may have to scale the thickness also:
 
Using `mydraw->properties.setDrawOrder(true)` draws all as polygons (also thickness = 1) but it's slower!


Here are an example:
```
mydraw->properties.setDrawOrder(true);  // drawing all with polygons
float _scaleFactor = Director::getInstance()->getContentScaleFactor() * 2;
mydraw->drawLine(Vec2(200,200), Vec2(400,200), Color4B::RED, 1.0f / _scaleFactor);
mydraw->drawLine(Vec2(200,300), Vec2(400,300), Color4B::RED, 2.0f / _scaleFactor);
```
A faster way is using a defined thickness array:
```
mydraw->properties.setDrawOrder(true);  // drawing all with polygons
float myScaleFactor = AX_CONTENT_SCALE_FACTOR();
float thickness[10];  /// max thickness is 9
for (int i = 0; i < 10; i++)
{
    thickness[i] = (float) i / (myScaleFactor * 2);
}
mydraw->drawLine(Vec2(200,200), Vec2(400,200), Color4B::RED, thickness[1]);
mydraw->drawLine(Vec2(200,300), Vec2(400,300), Color4B::RED, thickness[2]);
```


## UI Nodes

### Label

The **Label** node is part of the UI nodes. As its name suggests, it is used to display text on the screen. The process of creating and working with it is similar to that of a Sprite node, with the key difference being that you can specify how to create the label.

First, let's create a label using a `.ttf` font:
```
Label* myLabel = Label::createWithTTF("My text", "myFont.ttf", 20); // Text, font, font size in pixels

myLabel->setPosition(Vec2(100, 100);

scene->addChild(myLabel);
```
But it's also possible to create labels with the system font using `Label::createWithSystemFont`, or use bitmap fonts using `Label::createWithBMFont` (it will require a `.fnt` file).

Here are some modifiers for the Label node:
```
myLabel->setString("My new text"); // Changes the string
myLabel->setTextColor(Color4B::WHITE); // Changes the color of the text
myLabel->setHorizontalAlignment(TextHAlignment::CENTER); // Set the horizontal alignment of the text (also see "setVerticalAlignment")
```
A full list can be found in the [API documentation](https://axmol.dev/manual/latest/d2/d1f/classax_1_1_label.html).

### Scale9Sprite

The UI node **Scale9Sprite** allows you to stretch the inner part of a sprite while keeping its four corners intact, this is, without distorting them. This feature is very useful for creating custom buttons. The concept may be a bit confusing for beginners, so we recommend to check [this Wikipedia page](https://en.wikipedia.org/wiki/9-slice_scaling).
```
auto myButton = ui::Scale9Sprite::create("myUIElement.png);

myButton->setContentSize(Size(sizeX, sizeY)); // Set the desired size of the sprite
myButton->setPosition(Vec2(100, 100));

scene->addChild(myButton);
```
It is possible to fine tune the margins using this:
```
myButton->setCapInsets(Rect(7.0, 7.0, 1.0, 1.0));
// Alternatively, setInsetLeft, setInsetRight, setInsetTop, setInsetBottom
```
You can change the content size dynamically, and the Scale9Sprite will adjust automatically.

### EditBox

An **EditBox** is an UI element used for inputting text. You can use it to let your player introduce their username, or to make a complete login system. `ui::EditBox` is preferred over `ui::TextField` or `ui::TextFieldEx` because it uses the OS native elements, making it much more convenient, specially for sensitive information like passwords.

It uses a Scale9Sprite as the base for the field.

```
// Scale9Sprite will act as a background for EditBox
auto editBoxBackground = ui::Scale9Sprite::create("editBoxBackground.png");

// EditBox
auto editBox = ui::EditBox::create(Size(250, 50), editBoxBackground);

// Placeholder text
editBox->setPlaceHolder("Enter your message");
editBox->setPlaceholderFont("MyFont.ttf", 20);
editBox->setPlaceholderFontColor(Color3B::GRAY);

// Input text
editBox->setFont("MyFont.ttf", 20);
editBox->setFontColor(Color3B::BLACK);

editBox->setTextHorizontalAlignment(TextHAlignment::LEFT);

scene->addChild(editBox);
```

In order to get the user message, just use `editBox->getText()`.

Some of the modificators you can use for special fields (e.g. passwords, e-mails, etc) are the following: 

```
editBox->setMaxLength(30); // For limiting the length of the input

editBox->setInputMode(ui::EditBox::InputMode::SINGLE_LINE); 
// This affects which kind of OS keyboard will appear:
// EMAIL_ADDRESS (with an @), PHONE_NUMBER, NUMERIC (all numbers), etc.

editBox->setInputFlag(ui::EditBox::InputFlag::PASSWORD);
// PASSWORD, in order to hide passwords with dots and avoid suggestions
// SENSITIVE, for sensitive info like credit card numbers, also avoiding suggestions
```

Note: please be aware that if you change the font of a **password** field, the dots (⚫︎⚫︎⚫︎⚫︎) might not appear, depending of the font type used. Please use a font that has the dots included, or leave the default font as is.


### Other UI nodes

Other UI items are `ui::Button`, `ui::Menu` or `ui::LoadingBar`.

## Other nodes

### Particles

A particle system allows you to add complex effects (like explosions, fire, sparks or snow) in an easy and performant way. If you are interested in learning more about this topic, please check [this wiki entry](https://github.com/axmolengine/axmol/wiki/Particle-System).

### Tiled

You can use tile based maps created in Tiled in Axmol. To know more about this topic, please check [this wiki entry](https://github.com/axmolengine/axmol/wiki/Tiled).

### MediaPlayer

If you need to reproduce video inside your game or app, Axmol has included `ui::MediaPlayer`. In [this wiki entry](https://github.com/axmolengine/axmol/wiki/Media-Player) you can check the available formats for all the target platforms.

# Actions: adding movement

Games needs movement to express situations, or just to add some flavor. In order to move sprites around, Axmol uses **Actions**.

Let's say we want to move `mySprite` from its original position `(100, 100)` to a new position, `(300, 300)`. This is how we do it:
```
auto moveSprite = MoveTo::create(1.0f, Vec2(300, 300));
mySprite->runAction(moveSprite);
```
After `MoveTo::create` we have two elements. The first one is the duration (in the example, 1 second), and the second is the position where the sprite will move. After executing this code, the sprite will move in straight line from its original position to the new position. Again, actions can be created before or after adding the sprite to the scene.

There are lots of actions available. Here are some of them:
```
auto scaleSprite = ScaleTo::create(1.0f, 2.0f);  // Modifies scale (duration, final scale)
auto fade = FadeTo::create(0.5f, 0);             // Modifies opacity (duration, final opacity)
auto wait = DelayTime::create(1.0f);             // Adds a delay (duration) 
// Etc
```
A full list can be found in the [API documentation](https://axmol.dev/manual/latest/dd/d0d/group__actions.html).

## Grouping actions

In Axmol, it's possible to group actions together. For instance, you may want to spawn several actions simultaneously, or create a sequence of actions to execute one after another. This is achieved using the actions `Spawn` and `Sequence` respectively: `Spawn` for setting up simultaneous actions, and `Sequence` for setting actions to execute one after another. Here are two examples:
```
auto simultaneousActions = Spawn::create(action1, action2, action3, nullptr);

auto mySequence = Sequence::create(action1, action2, action3, nullptr);
```
Please note it must be ended with a `nullptr` to indicate the end of the list.  Alternatively, you can also pass a list of action pointers by using `ax::Vector` (similar to `std::vector`), and pass that list to the relevant `create` method, such as `Sequence::create(const Vector<FiniteTimeAction*>& arrayOfActions)` and `Spawn::create(const Vector<FiniteTimeAction*>& arrayOfActions)`.  If using `ax::Vector`, do not include a `nullptr` entry at the end of the list, since it is not required, and would result in an error.  

For example:
```
auto simultaneousActions = Spawn::create(action1, action2, action3, nullptr);
```
can also be written as:
```
ax::Vector<FiniteTimeAction*> actions = { action1, action2, action3 };
auto simultaneousActions = Spawn::create(actions);
```
This is particularly useful if the number of actions is decided at runtime, so actions can be added to the list based on some condition. For example:
```
ax::Vector<FiniteTimeAction*> actions;
actions.pushBack(action1);
actions.pushBack(action2);
if (someCondition == true)
{
    actions.pushBack(action3);
}
auto simultaneousActions = Spawn::create(actions);
```
Additionally, you can repeat the same action (or group of actions) a specific number of times using `Repeat`, or indefinitely using `RepeatForever`.
```
Repeat::create(actionToRepeat, numberOfTimes);

RepeatForever::create(actionToRepeatForever);
```
We can also mention here `CallFunc`. This action executes the code provided within its brackets when called. It functions as a customizable action, making it very flexible. For typical use, the following expression should work:
```
auto myCustomAction = CallFunc::create([=]() {
   // Write your code here
});
```
If you encounter issues using it, keep in mind that it relies on a lambda expression, which can be challenging for beginners to understand. Please refer to [this link](https://www.learncpp.com/cpp-tutorial/introduction-to-lambdas-anonymous-functions/) to learn more.

## Easings

Sometimes, we need more control over how an action's movement is executed. For example, we might want it to start slowly and accelerate toward the endpoint, start fast and decelerate as it reaches the endpoint, or start slow, accelerate, and then decelerate as it approaches the endpoint. These types of functions, which control the speed of animations, are called **Easings**.

Axmol provides `EaseIn`, `EaseOut`, and `EaseInOut` for the examples mentioned above. They act as actions that modify existing actions, similar to grouping or repeating actions. Here is an example of `EaseInOut` modifying the action `moveSprite` we created before:
```
auto moveSprite = MoveTo::create(1.0f, Vec2(300, 300)); 

auto easeMoveSprite = EaseInOut::create(moveSprite, 3.0f);

mySprite->runAction(easeMoveSprite);
```
The sprite will start accelerating, then it will move quickly toward its destination and finally decelerate gradually, arriving at the endpoint slowly. This will result in a less jarring, more natural animation.

## Speed

Similarly to easings, you can add a **Speed** action to another action in order to control the execution speed.

```
auto moveSprite = MoveTo::create(2.0f, Vec2(100, 100));  // Original action

auto speedMoveSprite = Speed::create(moveSprite, 1.0f);  // Setting the base value

speedMoveSprite->setSpeed(0.2f); // Setting the speed to a 20% of the original
```

# Event System

Axmol supports an event system, which is a way of communicating state changes and actions in a synchronous manner.  Events are dispatched (broadcast), and they are received by event listeners, which are registered with the event system.  The event listeners check the identity of the event, and process the event data if the identity matches what event the listener is interested in.

This event system is synchronous, so when an event is dispatched, it is also processed at the time that it is received.  So, if the event processing takes too long in one of the receivers, it could affect the performance of your application.  Keep event listeners lightweight, doing minimal processing, but if you do find that you require more intensive processing, then there are several ways to handle this, such as by using threads, or better yet the `JobSystem` implementation in Axmol, which uses threads internally.  The `JobSystem` will be covered in a later section.

So, the individual parts of the event system can be broken down into the following:

* Event Dispatcher - Responsible for broadcasting the event
* Event Listener - Responsible for receiving and processing the event data
* Event Data - The data passed along with the broadcast event

## Dispatching a custom event

To dispatch an event, we would need to use `EventDispatcher::dispatchCustomEvent(...)`.  There is a single instance of the event dispatcher, which you can access via `Director::getInstance()->getEventDispatcher()`.

`EventDispatcher::dispatchCustomEvent` has the following signature:
`void EventDispatcher::dispatchCustomEvent(std::string_view eventName, void* optionalUserData, bool forced)`

* `eventName` - the unique ID of the event which the listeners will check for
* `optionalUserData` - a pointer to data that is to be passed with the event, which defaults to `nullptr`
* `forced` - used to indicate if the event should be sent out regardless of enabled state. This defaults to `false`, and you should not set it to `true` unless you have a very specific need to do so.

An example of sending out a custom event:
```

struct MyEventData
{
    std::string name;
};
auto eventDispatcher = Director::getInstance()->getEventDispatcher();

MyEventData myEventData;
myEventData.name = "Bob";

// Send out event with ID "PRINT_NAME", passing a custom event data structure with a name field
eventDispatcher->dispatchCustomEvent("PRINT_NAME", &myEventData); 
```

To receive the event, we would have already registered the listener using:
`EventListenerCustom* addCustomEventListener(std::string_view eventName, const std::function<void(EventCustom*)>& callback);`

So, for this example:

```
EventListenerCustom* eventListener = ax::Director::getInstance()->getEventDispatcher()->addCustomEventListener("PRINT_NAME",
    [this](ax::EventCustom* ev) {
        if (ev == nullptr)
        {
            return;
        }
        // access the optional user data by calling ax::EventCustom::getUserData()
        auto* myEventData = static_cast<MyEventData*>(ev->getUserData());
        if (myEventData != nullptr)
        {
            // Do something with the "name" field in the data. For example:
            this->nameLabel->setString(myEventData->name);
        }
    });
```

Note that you do not need to create a custom structure to pass event data.  You can simply pass the data as-is, as long as you cast it correctly in the event listener. For the example above, let's say we just want to pass the text without the `MyEventData` structure:

```
std::string name = "Bob";
eventDispatcher->dispatchCustomEvent("PRINT_NAME", &name);
```
and in the listener:
```
auto* name = static_cast<std::string*>(ev->getUserData());
if (name != nullptr)
{
    // Do something with the std::string data passed in as a pointer. For example:
    this->nameLabel->setString(*name);
}
```

## Types of event listeners

As you may have noticed in the previous section regarding custom events, the type of event listener used is `EventListenerCustom`.  This is just one of the types of available event listeners that exist within Axmol. 

List of event listeners:
* `EventListenerTouch` - used to handle touch events
* `EventListenerKeyboard` - used to handle keyboard events
* `EventListenMouse` - used to handle mouse events
* `EventListenerAcceleration` - responds to accelerometer events
* `EventListenerCustom` - used to handle custom events

Each of the event listeners listed above have different requirements, which make sense only within the context of that type of event.  In the future, we will cover the most commonly used events in the following sections (WIP):

* Handling touch-screen events       
* Handling keyboard events       
* Handling mouse events       
* Handling accelerometer events       

# Adding audio

Games needs sound to give feedback to actions and situations, but also creates and atmosphere of the game and even adds to the storytelling. It's a fundamental part in the creation of a game.

## AudioEngine

Axmol Engine has `AudioEngine` as the main way to add sounds to a game. Sounds can be in `.mp3` and `.wav` formats. This is an example for a sound effect:
```
AudioEngine::play2d("mySound.mp3", false, 1, nullptr);
// Path, loop to false, volume and profile
``` 
For adding music to the game, it's recommended to loop the sound:
```
auto musicPlayer = AudioEngine::play2d("mySong.mp3", true, 1, nullptr);
// Path, loop to true, volume and profile
``` 
You can stop the music by using `AudioEngine::stop(musicPlayer)`.

Sound files are heavy. You can preload them by using the following:
```
AudioEngine::preload("sound.wav", [](bool success){
   AXLOG("Audio preloaded");
});
```

A full list of the available options can be found in the [API documentation](https://axmol.dev/manual/latest/d4/d5d/classax_1_1_audio_engine.html).

**To-be-continued**
