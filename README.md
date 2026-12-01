# in-class-activities
## Devlogs
### W1
Gaozan Ye, he/him

After I moved the camera out of the cat GameObject, the camera stopped following the cat because it was no longer a child of the cat and no longer inherited its movement.
[itch link](https://gaozany.itch.io/gdim-31-w1-in-class-activity)

### W2
Gaozan Ye, he/him

Create future Devlog sub-headers with the three # symbols, then write your Devlogs below them.
1. The r, g, and b variables are floats because RGB values use decimal numbers between 0 and 1, such as 0.3 or 0.7. Integers cannot represent these fractional values, bools only represent true or false, and strings store text.

2. The bounce counter is an int because it counts whole-number events: 0, 1, 2, and so on. Each collision adds one bounce, so decimal values are unnecessary. A bool cannot store a count, and a string would store it as text instead of a number.

3. After Step 4, the error “; expected” indicated that the statement was missing a semicolon. Adding it at the end fixed the syntax: g -= 0.1f;

### W3
Table 17 
### Activity1 :
1.GetResponse
Parameters: int friendshipLevel and bool knowsSecret.Return type: string.
The friendship level is assumed to be a whole number, and the secret flag is either true or false. The method returns the character’s dialogue as text.
2.SetLightDimness
Parameter: float sanityLevel, ranging from 0 to 100.
Return type: void.
A float allows decimal values. The method changes the lights directly, so it does not need to return a value.
3.DidPlayerHitBeat
Parameter: float pressTime.
Return type: bool.
The input records when the player pressed the key. The method returns true for an accurate hit and false otherwise. I assume the target beat time and timing tolerance are already stored elsewhere in the game.

### Activity2 :
I would compare classes and Components to Phoenix’s fireball ability in Valorant. A class is like the blueprint for the ability, while a Component is an instance of that ability attached to Phoenix’s character GameObject. Member variables store values such as damage, radius, and duration. Methods define actions the ability can perform, such as casting the fireball. The same blueprint could create multiple ability Components with different values.

### Activity3 :
At first, I could not see any color changes with the default speed threshold of 10. I changed the threshold to 0 for testing and saw the balls become brighter. I then tried thresholds of 3 and 5 and also observed the effect. This showed me that the color changes depend on whether the ball’s average speed exceeds the threshold. When it does, each collision multiplies the current RGB color values by 1.5. The changes accumulate because the code uses the updated color each time and does not limit the values. After enough collisions, all three RGB components of my chosen colors became very high, making the balls appear extremely bright and eventually white.

### W4 :
Gaozan Ye, he/him
Table 8

1. We added Rigidbody components to the "cat" and the "soccer ball" because they need to move and interact with the physics system. We did not add a Rigidbody to the "goal" since it does not need to move; instead, we simply enabled the "Is Trigger" option on its Box Collider. This allows the code to detect a "goal scored" event when the soccer ball passes through the goal area. The colliders for the cat and the soccer ball were not set as triggers, as they need to engage in physical collisions with other objects.

2. The game did not function as expected when first run. Because the Debug.Log statements were still commented out, no information was being output. Additionally, I had incorrectly placed the MadeGoal method inside OnTriggerEnter, which caused the code to throw errors. I moved MadeGoal outside of OnTriggerEnter and removed the comment markers. Furthermore, the soccer ball was not rolling continuously as it did in the video—it was coming to a stop too quickly—so I removed the "Freeze Rotation" constraints on its X and Z axes.

### W6 :
Table Number 8, work with Wei Chen

1. I was thinking that the DeerW5 class needs a Transform variable called _target to store and keep the GameObject that the deer will walk toward. My partner and I will use [SerializeField] like the CatW5 so I can choose the target in the Unity Inspector. For this activity, I decided to use the Cat GameObject as the target.

2. Me and my partner chose a plan to use the Start() method that Unity provides since we only need to set the deer's destination when the game begins, and we do not have to worry about it afterward. I did not think we needed an Update() method because the NavMeshAgent can handle the movement after receiving its destination by itself.

3. When the game get started, the Start() method should use GetComponent<NavMeshAgent>() to get the NavMeshAgent Component attached to the Deer. Then, it should call SetDestination() using the Cat's position through _target.position. This will allow the deer to automatically walk toward the Cat's starting position by following the NavMesh.

### W7 :
Table Number 8, work with Wei Chen

#### Activity 1: Class Resource Guide
My assigned category was Unity Coding.

[Shared Google Doc](https://docs.google.com/document/d/1F78Fx8NinOQnaUd4iHZIwK7Ql3RlhhHgiyIwT_JT4_k/edit?tab=t.0)

#### Activity 2: Pair Programming
Plan for BatW6 Class
1. Open C# script called BatW6.cs.
2. Attach the BatW6 Component to all 10 Bat GameObjects.
3. Add a float variable called _moveSpeed to control how fast the bats move.
4. Use [SerializeField] so the movement speed can be changed in the Inspector.
5. Add a Transform variable called _cat to store the Cat's position.
6. Use Update() to make the bats move toward the Cat every frame.
7. Calculate the direction between the bat and Cat using Vector3.
8. Use _moveSpeed and Time.deltaTime to control the movement.
9. Create two public methods, StartChasing() and StopChasing(), to enable and disable the chasing behavior.
10. Use Start() to call StartChasing() for testing.
11. Run the game and check if all the bats chase the Cat.

1. The `BatW6` class needs a serialized `Transform` variable named `_playerTransform` to store the Cat's Transform, a serialized `float` named `_speed` to control movement speed, and a `bool` named `_isChasing` to record whether the bat should currently chase the Cat.
2. The class needs Unity's `Update()` method, which runs every frame. For Part 1 testing, it also temporarily uses Unity's `Start()` method. We write two public methods named `StartChasing()` and `StopChasing()` so that `BatManager` can control each bat.
3. `Update()` checks `_isChasing` and uses `Vector3.MoveTowards()` to move the bat toward the Cat when chasing is enabled. `StartChasing()` sets `_isChasing` to `true`, and `StopChasing()` sets it to `false`. The temporary `Start()` method calls `StartChasing()` for Part 1 testing and is removed for Part 2.

### W8: 
Gaozan Ye, he/him

The original Step 2 used `Vector3.forward`, which always points in the same world-space direction. Because of this, the Muskrat would not move in the direction it was facing after turning. I replaced it with `transform.forward`, which uses the Muskrat’s local forward direction and allows it to move forward and backward based on its current rotation.

### W9:
Gaozan Ye, he/him
Table Number 8, work with Anzhe Huang and Wei Chen.
I decided to do a 2D game for the final.
As a group we came up with a diagram to represent various aspects of our game.
Diagram: [\[insert Google Drawing\]](https://docs.google.com/drawings/d/1286u662xloXkmZQefktn-Hat1Bzrf9WbO-rhysgP6_E/edit?usp=sharing). 
I was responsible for parts of the Environment and all of Kickable Items.
These included the various objects to act as floors and other standing structures: ground, platform, Tilemap Renderer, Tilemap Collider 2D and static Rigidbody 2D.
The various objects which could be kicked: KickableItem script, Sprite Renderer, Rigidbody 2D, Box Collider 2D, type of item and how it would be kicked.
I included arrows from Player to the various kickable objects to indicate the application of a force, from each object to the GameManager to indicate returning its type, and from the various objects in the Environment to indicate support of and collision with Player and other objects.
We all then determined methods of communication between the remaining objects: Player, GameManager, UI, Environment and Kickable Items.

for my final milestone1
I opened the provided 2D Unity starter project and checked the Main scene. The scene already includes the Player, GameController, Canvas, and EventSystem. I also confirmed that the game timer is set to 30 seconds.
I started building the environment by creating a Grid and a rectangular Tilemap. The Tilemap will be used to create the ground and platforms for the 2D platforming level. I add a Tilemap Collider 2D so the player can stand and jump on these surfaces.

### W10
Gaozan Ye, he/him 
Table 8. Group members: Anzhe Huang, Wei Chen. 
Using my group's Final Plan from last week as a base, I have added more detail on how I think item rarity and the associated score will work.
Link to my more detailed Final Plan: https://docs.google.com/drawings/d/1286u662xloXkmZQefktn-Hat1Bzrf9WbO-rhysgP6_E/edit?usp=sharing
Read through FM2 criteria. 
Included an ItemRarity enumeration type, taking one of the values Common, Uncommon, Rare.
Each kickable item would have a corresponding ItemRarity.
When a kicked item hits something else, the appropriate number of items would be added to the relevant total, in the GameController.
Show totals for all 3 rarities of items in the Checklist.
Final score would be number of Common plus 2 times number of Uncommon plus 3 times number of Rare.
Fleshed out relationships between Player, various Kickable Items, GameController and various UI.


## Open-Source Assets
### W1
- Animals: https://assetstore.unity.com/packages/3d/characters/animals/animals-free-animated-low-poly-3d-models-260727 
- Low-poly environment: https://assetstore.unity.com/packages/3d/environments/landscapes/low-poly-simple-nature-pack-162153 
