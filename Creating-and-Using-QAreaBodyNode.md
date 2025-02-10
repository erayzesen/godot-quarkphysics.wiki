Unlike other physics objects, QAreaBodyNode objects do not engage in physical interactions with other objects in collisions. Instead, they serve as areas in the scene that detect when other objects enter or exit their boundaries (via `collision_enter` and `collision_exit` signals).

Additionally, QAreaBodyNode objects can remove gravity from dynamic objects within them (`gravity_free`) or apply a specific force to those objects (`linear_force_to_apply`).

## How to Use collision_enter and collision_exit Signals

When a QBodyNode object first collides with a QAreaBodyNode, the collision_enter signal is triggered. When it exits the collision, the collision_exit signal is triggered.

Below is an example of a QAreaBodyNode script that increases the player's score by 1 when collision_enter occurs and destroys itself when collision_exit occurs.

```gdscript
#Code snippet goes here
```
## QAreaBodyNode Properties in the Inspector
* ***Gravity Free*** -`gravity_free` : Disables gravity for all dynamic objects that remain in collision with the QAreaBodyNode. This is disabled by default.
* ***Linear Force to Apply*** -`linear_force_to_apply` : Applies a specified force to all dynamic objects that remain in collision with the QAreaBodyNode every frame. The default value is Vector2(0,0).

___

To learn more about all the methods and properties of QAreaBodyNode, refer to the [QAreaBodyNode](#) page.

