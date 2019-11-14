This page is just here to let you know of the existence of the Spatial Relationship system, which is just a convenient and efficient way to let some logic fire when 2 things move relative to each other. This is used, for example, for allowing players to drag and drop storage objects in the world to themselves to view them and closing them automatically when the player moves away.

This is a more efficient alternative to Update() polling, where you would check if the objects are out of range on each frame. Instead, it only checks when the objects move.

The main API for this system is in the static `SpatialRelationship` class. Refer to the documentation there for details. In brief:

1. Activate a relationship using SpatialRelationship.ServerActivate and passing it the relationship to define. For example, define a range relationship using `RangeRelationship.Between` to allow some logic to be run when objects go a certain range away from each other. If necessary, you can define your own relationship type by subclassing BaseSpatialRelationship.
2. Now the relationship will be checked every time the objects move relative to each other. In the case of RangeRelationship, it will be ended and a callback will be invoked when they go out of range of each other.

See an example of usage in `InteractableStorage`.

At the time of writing, relationships only work on the server-side, but it would be possible to extend it to client-side if needed.

All of the Spatial Relationship code lives in Scripts/Tilemaps/Behaviors/Objects/SpatialRelationship
