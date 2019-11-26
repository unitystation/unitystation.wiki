This page describes the construction system. This includes the build menu that lets you pick from a list of things to build using a material in hand, and the (to be implemented) stateful interaction system for interacting with things to construct / deconstruct / hack them.

### Build Menu
To allow an object to function as a building material so that a menu shows when it is activated in hand, simply add the Has Build Menu component to it, and create a Build List asset (Create > Construction > Build List) defining each of the things it can build along with their cost. Select this asset in the Has Build Menu component and you are done.

### Stateful Interactions for Construction / Deconstruction / Hacking
TODO: Not yet implemented