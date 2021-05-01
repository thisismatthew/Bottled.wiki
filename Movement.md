![Potion Jump](https://user-images.githubusercontent.com/47026654/116797161-01121000-ab26-11eb-903e-b4eedd96706a.PNG)

As a 3D platformer, the movement and camera are paramount to the feel of the game and alone require a lot of development and experimentation. We have based the movement code off of a popular C# movement library for unity known as Kinematic Character System, using this as a foundation rather than the in-build Rigidbody System. To speed up development further in the prototyping phase we have used placeholder animations sourced from Mixamo.com. 

## Planned movement & Camera Features

* Running - _The bottle runs in response to controller/keyboard input. Moving slowly when given gentle controller input and more quickly after prolonged input. The character should stick to moving platforms as long as they are stable._

* Jump - _The bottle's jump depends on how long you hold the jump button. The bottle can perform short precise hops as well as longer higher jumps to bridge wider gaps and jump up ont surfaces._

* Dynamic Camera - _The camera should allow the player to control it fully in large areas but lock into perspective in others so that there can be sidescrolling sections in an open room or framed shots in certain areas._

* Cracking/Resetting - _The bottle will crack when falling from a great height, when crushed by a heavy object, or flung at a great speed. After its cracked animation, it shall reform (screen wipe/blackout) back at a starting checkpoint, reconjured by the witch._

* PickUp/Dropping - _The bottle should be able to pick up and put down smaller objects, allowing it to carry objects to solve environmental puzzles, such as filling the cauldron with ingredients._

* Pushing/Pulling - _Some objects may be too heavy to pick up and instead the bottle can attempt to push or pull them around on semi-set paths._

* Ledge Climb/Climbing - _The bottle should be able to grab onto ledges it can reach and shuffle along them, jump off from them, drop down, or jump up. This allows the bottle a greater means of movement in the more vertical levels._

* Coyote Time - _The bottle is able to jump a few milliseconds after leaving the ground walking off a ledge to allow for more satisfying jumps._

**Wishlist Features**
* Rolling - _When traveling at a great speed on the ground the bottle transitions from a run into a roll, gaining speed down slopes._

* Multiple Bottles - _Being able to swap between different potion bottles filled with different potions could make space for more complex sequenced puzzles._

* Bouncing (trampolines) - _Having bouncy sections in the level could create some fun vertical platforming puzzles._

* Auto stopping at ledge edges - _In a game where falling from a ledge high up means your instant death, this feature could provide a real QoL boost. 