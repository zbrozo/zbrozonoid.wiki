# Assumptions

Game is a free clone of Arkanoid but my goal is to add "cooperative multiplayer mode":
- two people are playing using two different mouses on one machine 
- to pass a level there is need to destroy all bricks in a level (alone or together - in cooperation)
- there will be possibility to play together in multiplayer on two different machines seeing the same level screen 

# Technical assumptions

* Multi platform provided by Mono and SFML library
* Mono Develop IDE (https://www.monodevelop.com) is my Environment either on Linux and Windows
* Game should work both on Linux and MS-Windows
* Two machines multiplayer will be release using RestAPI

# Programming goals
* I want to implement and learn Design Patterns like State Machine, Strategy, Command, Factory
* I want to use some C# specific techniques
* I want to add Unit Tests with TDD approach - difficult... eh

# Found Issues:
* I've found that a mouse is being frequently "removed" in a X11 system and attached again. ManyMouse_PEvent library detects remove event but don't handle repeated attach. So temporarly I remove handling XISlaveRemove. 
Interesting info: http://who-t.blogspot.com/2009/06/xi2-recipies-part-2.html

# Resources:

Backgrounds:
* https://opengameart.org/content/color-background-pack-1
* https://opengameart.org/content/color-background-pack-2


