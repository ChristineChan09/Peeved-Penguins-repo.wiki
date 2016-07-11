This is the repo for my game, Peeved Penguins, which is a clone of Angry Birds.

## Table of Contents
  * [Game Design](#game-design)
    * [Objective](#objective)
    * [Gameplay Mechanics](#gameplay-mechanics)
    * [Level Design](#level-design)
  * [Technical](#technical)
    * [Scenes](#scenes)
    * [Controls/Input](#controlsinput)
    * [Classes](#classessks)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)

---

### Game Design

#### Objective
The goal is to protect penguin eggs and stop seals from stealing them. The user uses a catapult to launch penguins in the air and tries to knock down ice structures, which the seals are hiding in. 

#### Gameplay Mechanics
This game is a turn based, single player game. It doesn't have social aspects, per se, but it encourages discussion and comparison through competition. The game spawns a nearly infinite number of penguins, even after the initial goal of knocking over the ice structures has been completed. Pressing the restart button will rewind the game back to the beginning. 

#### Level Design
Requirements for each level include the ice structures, the seal enemies, the penguin protagonists, and the catapult. The "menacing" bear and the cheering penguins are background decoration to make the game a little nicer looking and are not absolutely necessary. The ice structures will vary from one level to the next in order to make the game more challenging.

[Back to top ^](#)

---

### Technical

#### Scenes
There aren't any screens that could be removed from the MVP because there are only two screens. There is a main screen with a play button. Pressing play then takes players to the game screen. "After MVP" it would be nice to have more than one level. The game is not very challenging at the moment.

#### Controls/Input
This is a single touch game, controlled by the user's finger. The user draws back the catapult by moving their finger back in a continuous motion. 

#### Classes/SKS
* Classes
  * [list classes needed and some basic information about required implementation]
* SKS
  * [list SKS files you will need to create]

[Back to top ^](#)

---

### MVP Milestones
This is the section that should get updated the most often. You will be keeping track of what tasks you plan on completing each week. If you're new to projects this long, you will have to make best guesses as to how long things will take.

Before ordering your tasks on a week by week basis, first list every task on your plate. This should include everything you've listed in your GDD that will be in your MVP and all the non-technical work your game requires.
For every task, estimate how many days it will take. If you think it will take less than a day, round up to a day.

#### Week 1
_planing your game_
Build a bear and put it in its own .sks file. Add two images, the bear body with no arm and a separate arm image that will move. Set the anchor point of the arm in order to rotate it. Create custom rotation for the arm, add a timeline and set it to loop continuously. Create a penguin.sks file and make it physics enabled. Access the penguin with MSReferenceNode.swift. Create the seal and set the physics body. Keep project neat by moving game objects into their own folder. 
#### Week 2
_finishing a playable build_
Add a MainScene.sks file. Create a play button and set the custom class to MSButtonNode. Modify GameViewController.swift so that the new main menu will load first. Create MainScene.swift file to actually access the play button. Connect MainScene.swift and MainScene.sks. Add a catapult and a separate catapult arm. Modify GameScene.swift to connect the catapult arm and spawn penguins, which can be launched into the air. Enable ground physics so that the penguins will fly across the screen. 
Drag in different ice blocks to create ice structures. In order to knock over the ice blocks, they must have physics bodies. Set body type to bounding rectangle. Add a camera and assign it to the scene. Set a target for the camera to follow, the penguin, in this case. The camera should now follow the penguin and you can finally see the ice block smashing action for yourself. The camera will move outside of the game scene unless we clamp camera scrolling. First working build of the game built!
#### Week 3
Add a restart button, set custom class to MSButtonNode, and parent to camera. Connect the catapult and catapult arm with joints. Use SKPhysicsJointPin to do this. If the player starts touching the catapultArm, create a springJoint between a touchNode and the catapultArm so the they can pull the catapult back. Dynamically creating a spring joint so that when the player lets go of the catapult arm, the joint is destroyed, which will release the catapult arm and sets everything in motion. Replace the default touchesBegan() method. Implement the touchedMoved method so that the touchNode is tracking the player's touch, allowing them to pull back the catapult arm.

#### Week 4
* Once the player releases their touch, the touchJoint needs to be severed, which will release the joint holding the catapult arm and touchNode. Use the touchesEnded method and add it to the GameScene class. The catapult arm is now working! Pin the penguin to the GameScene class. This will spawn a penguin and pin it to the bucket area of the catapult arm. Fine-tune the physics simulation so that you find the balance between what's fun and what's realistic. Add meaningful collisions between the seals and any other object in the game. Use CategoryBitMask so that you're informed whenever anything collides with a seal, even another seal. Use the collisionImpulse property to see how hard the seal was hit and if it should be removed from the scene. Add the dieSeal method to remove the seal. 


#### Week 5
_starting the polish_
Add particle effects. Add some code to the dieSeal method to enable a smoke effect whenever a seal is eliminated. Add sound effects with playSoundFileNamed SKAction. Add a little background to make the game look nicer. Animate some penguins to sit around the catapult and jump up and down. Desynchronize the actions so that all the penguins are not jumping at the same time. After the penguin flies off, make the camera scroll back to the catapult. Add some code to the camera clamp in update and reset the camera in touchesBegan. 

#### Week 6
_submitting to the App Store_
The game is finished! While it lacks polish, it's at least fully playable. Add at least two more levels before submitting to the App Store. 

[Back to top ^](#)