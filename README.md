# Lil Homies

```{r}
print("test")
```

## Specs

### Goals

- Complete total amount of chores for room
- Balance who is doing chores
- Balance what chores each person is doing
- Maintain enough chore energy by having fun

### Constraints

- Chores are weighted by difficulty, importance for room, and player preference
- Players have preference profiles for fun, e.g. musician, artist, etc., and chores, e.g. hates dishes, likes vacuum
- Player count increases with level difficulty
- Chores bounce around until completed? Or losing it means you have to wait to get chance to complete?
- Day timer
- Compound chore if ignored too long, e.g. clean shower turns to cleaning shower mold, harder and higher priority?
- Fun related to chores, e.g. take bath, but can only do if clean

### Powerups

- Split control of players
- Player size or shape
- Players mirror each others movement vs parallel

### Penalties

- Reduced speed
- Player size shape
- Temporarily no fun
- Lower energy
- Player speed mismatch
- Reverse controls

---

## Project Plan

### Overview
Game Title: Lil Homies
Platform: TIC-80
Programming Language: Lua
Development Approach: Iterative, with at least three iterations adding features progressively.

### Iteration 1: Minimum Viable Product (MVP)
Objective
Establish the core gameplay mechanics, including player control, basic chore interactions, and a simple scoring system.

Features to Implement
Player Control and Movement

Multiple Characters: Implement multiple player characters (Lil Homies) using your existing character structure.
Movement Mechanics: Allow players to move left, right, jump, and crouch.
Gravity and Physics: Utilize the gravity and collision mechanics you've already developed.
Chore Objects

Chore Representation: Represent chores as collectible items that bounce around the screen.
Chore Properties: Assign basic properties like type, difficulty, and importance.
Chore Interaction: Allow players to collect chores by touching them.
Basic Chore Completion

Chore List: Each player has a chore list (inventory) that stores collected chores.
Completion Mechanism: Implement a button (e.g., "B" button) that allows players to "complete" a chore from their list.
Scoring System: Track and display the number of chores completed by each player.
Day Timer

Timer Implementation: Add a day timer that counts down, representing the time limit to complete chores.
Game Over Condition: The game ends when the day timer reaches zero.
Basic UI Elements

HUD Display: Show each player's chore count, energy level (placeholder for future), and the day timer.
Development Steps
Extend Character Structure

Add properties to each character: chores (list), score, energy (initialize but not yet used).
Implement Chore Objects

Create a chores table containing chore objects with basic properties.
Use existing bouncing mechanics to make chores move around the room.
Collision Detection

Implement collision detection between players and chores.
When a collision occurs, add the chore to the player's chores list and remove it from the screen.
Chore Completion Mechanism

Assign a button to complete chores (e.g., btnp(5) for the "B" button).
When pressed, remove a chore from the player's chores list and increment their score.
Day Timer

Add a timer variable that decreases each frame.
Display the timer on the screen.
Implement a game-over screen when the timer reaches zero.
User Interface

Display each player's score and remaining chores on the screen.
Position HUD elements so they don't interfere with gameplay.
Testing Goals
Ensure players can move and interact with chores smoothly.
Verify that chores are collected and can be completed.
Confirm that the day timer counts down and triggers the game-over condition.

### Iteration 2: Introducing Player Preferences and Energy Mechanics
Objective
Add depth to the gameplay by introducing player preferences for chores and fun activities, implement an energy system, and balance chore assignments.

Features to Implement
Player Preferences

Chore Preferences: Each player has likes and dislikes for certain chores.
Fun Preferences: Each player has preferred fun activities (e.g., musician, artist).
Chore Weighting

Difficulty and Importance: Chores have weights based on difficulty and importance to the room.
Preference Impact: A player's preference affects the efficiency of completing a chore.
Energy System

Energy Attribute: Utilize the energy property for each player.
Energy Consumption: Completing chores consumes energy.
Energy Restoration: Engaging in fun activities restores energy.
Fun Activities

Activity Objects: Place fun activity objects in the room (e.g., musical instruments, art supplies).
Conditional Access: Some fun activities require certain chores to be completed (e.g., can't play music if the room is dirty).
Chore Evolution

Neglected Chores: If chores are ignored for too long, they become more difficult or urgent.
Compound Chores: Implement logic where chores evolve into more significant tasks if left undone.
Enhanced UI Elements

Energy Display: Show each player's energy level.
Chore Details: Display chore difficulty and importance when collected.
Development Steps
Update Character Structure

Add chore_preferences and fun_preferences to each character.
Modify the energy property to reflect the player's current energy level.
Adjust Chore Properties

Expand chore objects to include importance, difficulty, and a time_to_evolve counter.
Modify Chore Collection and Completion

Adjust the time or energy required to complete a chore based on player preferences.
Implement energy consumption when completing chores.
Implement Fun Activities

Create fun activity objects with properties like type and required_cleanliness.
Allow players to interact with fun activities to restore energy.
Chore Evolution Logic

Increment the time_to_evolve counter for each chore not collected.
When the counter reaches a threshold, increase the chore's difficulty and importance.
Update UI Elements

Display energy bars or numerical values for each player.
Show icons or indicators for fun activities and their availability.
Testing Goals
Verify that player preferences impact chore completion efficiency.
Ensure energy levels decrease and increase appropriately.
Test the evolution of chores when neglected.
Confirm that fun activities restore energy and have conditional access.

### Iteration 3: Power-ups, Penalties, and Advanced Mechanics
Objective
Enhance gameplay complexity by adding power-ups, penalties, more advanced chore dynamics, and level progression.

Features to Implement
Power-ups

Control Modifiers: Power-ups that split control between players or mirror movements.
Temporary Boosts: Power-ups that increase speed or energy regeneration.
Penalties

Reduced Speed: Players may suffer speed reduction as a penalty.
Control Reversal: Controls may reverse temporarily.
Energy Drain: Players may temporarily be unable to engage in fun activities.
Advanced Chore Dynamics

Chore Bounce Behavior: Chores bounce around until collected, increasing in speed over time.
Losing Chores: If a player loses a chore (e.g., fails to complete in time), they must wait before attempting it again.
Level Progression

Increased Difficulty: As levels progress, more chores appear, and player count increases.
Compound Chores: Higher levels introduce chores that compound more rapidly when ignored.
Player Interaction Mechanics

Cooperative Elements: Players can assist each other with chores.
Competitive Elements: Introduce a scoring system that rewards efficiency and balance.
Finalizing UI and Feedback

Enhanced HUD: Display power-up effects, penalties, and level progression.
Audio-Visual Feedback: Add sound effects and animations for key events.
Development Steps
Implement Power-ups

Create power-up objects with effects like split_control, mirror_movement, and speed_boost.
Program the logic for applying and timing power-up effects on players.
Add Penalty Mechanics

Define conditions under which penalties are applied (e.g., neglecting chores, low energy).
Implement the effects of penalties on player attributes and controls.
Enhance Chore Behavior

Modify chore movement patterns to become more erratic over time.
Implement logic for chores to become temporarily unavailable if a player fails to complete them.
Develop Level Progression

Create a system to advance levels after certain conditions are met.
Adjust the number of chores, their difficulty, and player count with each level.
Implement Player Interaction Mechanics

Add the ability for players to trade chores or assist each other.
Introduce competitive scoring elements while maintaining cooperative goals.
Finalize UI and Feedback

Update the HUD to include new information (e.g., level indicators, power-up timers).
Add sound effects for collecting chores, power-ups, and penalties.
Incorporate animations for bouncing chores and penalties.
Testing Goals
Ensure power-ups activate correctly and their effects wear off after the intended duration.
Verify that penalties are applied under the right conditions and have the correct effects.
Test level progression and scaling of difficulty.
Confirm that the UI accurately reflects all new gameplay elements.

### Final Notes
Testing and Iteration: After each feature implementation, thoroughly test to identify and fix bugs.
User Feedback: If possible, have others playtest the game to gather feedback on gameplay and balance.
Balancing Mechanics: Continuously adjust parameters like energy consumption, chore difficulty, and timing to achieve balanced gameplay.
Code Refactoring: As the project grows, consider refactoring code to maintain readability and efficiency.
Documentation: Comment your code and maintain documentation for functions and game mechanics.
