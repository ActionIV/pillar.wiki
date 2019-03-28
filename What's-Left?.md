## v1.0
* End battle calculations (gold, meat, stats, skills)
  - Meat and item drops are 20% base chance + 1% for each monster in a group. Gold would not drop (for that group) in these cases
  - Use posts 12-18 in "Bug Fixes!" thread as a guide for how to avoid propagating bugs
* Missing combat sets from existing target types
  - Martial Arts
  - Rolling hit on some Ranged Group attacks
* Dealing with Effects column (Erase, Steal, Critical)
* Command usage
  - Add usage counts to character sheet
  - Decrement used abilities at end of round
  - Seems enemies don't decrement skills when used. Probably okay to leave as-is
* Bugs
  - Confused character erects a shield barrier if a shield is the confused command prior to regaining sanity in that round. Comes from changing logic to allow barriers to occur at the beginning of a round instead of upon acting
    * Add a flag to ensure actor is not confused to barrier logic. If confused, no barrier
    * Could apply to counters, too
  - Clearing the command for a "regained sanity" character and replacing it with their initial command isn't working. This is only a problem for auto-rounds and can be managed with an input, but sucks for Surprise rounds since that uses the same logic
  - Ordering on Allies and All Enemies is based on initiative (sorted combatants list), not on presentation (party order and enemy groupings)

## v1.1
* Allow for reloading battles mid-sim. This will facilitate changing commands (and participants) between rounds and without needing to exit the sim entirely
* Monster evolution calculator
* Throw error if player uses an ability with 0 uses
* Consider adding a block property to the Actor class that is set when a shield or blocking skill is used. Check would then be against a defender stat instead of needing to dig through command logic during another character's turn. It would reset at the end of a round
* Rework sim to remove "Player" and "Enemy". Restructure to use "not my party" and allow for multiple parties. Key to having multi-front battles and PvP (though PvP might still be functional based on targeting, but end of battle would not be automatic)
* Rework stats so base stats are on "Players" sheet and simulator calculates current stats based on equipment?
  - Spreadsheet now does the work
* Split Family into its own field on the "Weapon" sheet?
  - Similarly, allow for multi-element attacks? [Already can using the "contains" string logic with some rewriting]
* Random encounter generator - or is that a separate file altogether?