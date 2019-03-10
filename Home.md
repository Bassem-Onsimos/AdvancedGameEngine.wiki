# AdvancedGameEngine Documentation  

## What is it?

AdvancedGameEngine is a cross-platform game-engine framework created in Java. It allows you to create games easily by using the simple prototype it provides. I created this because it seemed convenient to do all the routine work of game creation once and for all, to do it nicely and never worry about it again, and life has been easier ever since!

## What does it primarily do?

* It creates a resizable and scalable window for your game, with custom sizes.
* It creates a multi-threaded game loop, one for updates and one for renders, to maximize performance. It also controls FPS with different options to suit the needs of your game.
* It provides keyboard and mouse inputs.

That is how it started, but then I thought of transferring it into some kind of a library to allow it to do more things that you are likely to need when you create a game. So here is what it also provides:

* It allows the usage of different resources; like images, sprites, and sound.
* It provides different game states (e.g. before game, in game, pause, after game), and allows an easy transition between these different states.
* It provides integrated menus and submenus, with different options preprogrammed and ready to be used easily.
* It provides an integrated game panel that can be used to show data during the game, data are updated automatically in the panel upon each change.
* The panel and the menus are highly customizable, in terms of colors, fonts and the number of items included.
* It provides a fully functional stopwatch, to be used in your game if needed.

## How to use it?
1. Place **AdvancedGameEngine.jar** in your project folder, you can find the jar file here in this repository in the folder named **"dist"**.

2. Locate **AdvancedGameEngine.jar** in your project folder and add it as a **library** to your project, use **relative pathing**.

3. Create a class **Game**, that extends the abstract class **AbstractGame**.

4. Add the constructor:

   **public Game(int width, int height, float scale) {**

        super(width, height, scale);

   **}**

   Do not edit the constructor!
 
5. Implement all the abstract methods, which are:

* **public void initiate() :** This method is called once by the constructor, put everything you want done before the game starts here. Anything you want to initialize should be initialized here, not in the constructor.

* **public void update() :** This method is called continuously by the game loop, as much as the computer can actually, it is responsible for updating the game continuously. You can use the function getElapsedTime() to get the time elapsed between updates.

* **public void render(Graphics2D g) :** This method is also called continuously but the game loop, it is responsible for updating what is appears on the screen during the game, each call of render is a frame drawn on the screen. You can use all the functions provided by the Graphics2D library. There are many modes in which you can adjust how frequent does this method get called, and hence how many frames per second are displayed. By default frame rate is set to 60 FPS, but you can call the function setFPSlimited() with various inputs to achieve different settings.

    **setFPSlimited(false)** will make the game loop show as much frames per second as it can, FPS will vary depending on the processor, how much a single frame takes to be drawn, and the environment in which the game runs.

    **setFPSlimited(true)** will limit FPS to 60, which is the default setting.

    **setFPSlimited(true, int FPStarget)** will limit FPS to whatever frame rate target you specify as an input, with a minimum of 1 and a maximum of 1000, given that the FPS target it is achievable, of course. The game loop will do its best to achieve the target, but the resulting FPS might be less depending on the conditions specified above in the unlimited FPS mode.

6. Create a **main class** to start the project from, and in your **main function** initialize Game as follows:

     **Game game = new Game(width, height, scale);**
     
     Where width and height are integers, specifying the game canvas' width and height in pixels, these are the actual pixels you'll draw on. 
     
     
     While scale is a float that specifies how many pixels will each canvas pixel take in screen pixels. So, for example, window width will be calculated as follows: (window width = width * scale).
When a window is resized later on, this scale variable is edited. Windows are resizable by default, but you can turn that feature off by calling the function **setResizable(false)** in the **initiate()** method.



##


So, in a nutshell, this is how to create a game using this game engine. Your game now is up and running! I haven't yet said anything about how to use the various features provided in its library, like inputs, graphics, game panel, game menus, game states, etc. But hopefully, I will find the time to provide a full documentation of this library and all the methods it provides soon enough. Until then, you can find many games made using this game engine in my repositories, take a look at them, you'll find the whole thing pretty easy to follow. Feel free to contact me about any issues in this, or if you need help using it.