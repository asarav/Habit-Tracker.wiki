A prioritized list of items to cover in the MVP.

1. Goals List
   * Three Levels Deep (Utilizes a tree structure that can be used for specifying goals and subgoals)
   * Final Level Specification (This will be generated based on the number of goals. Ideally, we would like to keep the level under 100. The point of this is to create a "final" version of the user's self to level up to.)
2. Quests
   * Items (Tasks and activities that are used towards reaching a goal.
   * Optional Deadlines
   * Optional Quantities with Configurable Units (Should be incremental)
   * Categories to associate with Guilds
   * Rates/periods (If it has a quantity, is that quantity time based and should that quantity enforce consecutive times. E.g., do something "x" days in a row).
3. Achievements (Hall of Legends)
   * Completed quests.
   * Completed goals.
   * Date of Completion
4. Profile
   * Character Level
   * Guild Rank
   * Profile Picture
   * Character Description

Technical Challenges (We'll need to figure these out before implementing anything to ensure optimal architecture and software design):
1. Editable Tree Structure (Bonus: Drag and Drop functionality)
2. Saving User Data
3. Retrieving saved user data
4. Navigation