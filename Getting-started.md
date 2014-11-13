# Opening the window

The first thing to do is to create a game object, this will open the window for you. To create the game object you need to have a Screen object. The screen object is what is currently displayed on the screen.

Take the helloworld example:

```nim
import math

import screen
import game

#

type
  ExampleScreen* = ref object of Screen
    time: float32

##

proc createScreen*(): ExampleScreen =
  result = ExampleScreen()


method Init*(screen: ExampleScreen) =
  screen.time = 0

method Update*(screen: ExampleScreen, delta: float32) =
  screen.time += delta

  var r,g,b: float32

  r = 0.5'f32 + math.sin(screen.time * 0.6) * 0.5'f32
  g = 0.5'f32 + math.sin(screen.time) * 0.5'f32
  b = 0.5'f32 + math.sin(screen.time * 1.4) * 0.5'f32

  ludens.SetClearColor(r, g, b)


### Create the game

var shooter = game.create(startScreen = createScreen(),
                          title = "Hello world",
                          vsync = true,
                          fullscreen = false,
                          width = 800,
                          height = 600)

shooter.SetOrthoWidth(800'f32)
shooter.Run()
```

There is a screen object with an Init and Update method. While the game is running the Update and Render method of the current screen will be called for each frame. 

The helloworld example doesn't have a Render method so the only thing happening is clearing the screen. We see the color changing because the update method is changing the clear color every frame.
