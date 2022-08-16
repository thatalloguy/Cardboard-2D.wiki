Welcome to the Cardboard-2D wiki!

what will be covered in this wiki?
 -Creating window
 -Entities
 -Game loop
 -Input
 -Moving Entities



# Creating the window
first import the carboard module
`from cardboard import *`
and pygame
`import pygame`

now lets create an window
`window = Board(Width, Height)`
||Other things you could add are:||
`title` EXAMPLE: `title="Hello world"`
`bg`    EXAMPLE: `bg=(255,255,255)`
`fps`   EXAMPLE: `fps=60`
`fullscreen` EXAMPLE: `fullscreen=True`
`icon`  EXAMPLE: `icon="images/icon/icon.png"`


lets update the window
`window.update()`


# Creating a Camera
`camera = Camera()`

# Creating an Entity

now making an entity is easy
`bob = Entity(camera,"bob",[500,500],Sprite(path="bob.png"), 250, 250)`


# The game Loop
`while True:`
`events = pygame.event.get()
    for event in events:
        if event.type == pygame.QUIT: 
            pygame.quit()`
`  window.update()`













