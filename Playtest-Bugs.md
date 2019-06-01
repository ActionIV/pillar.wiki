### BUGS
* Need mid-battle position change as an action

### IMPROVEMENTS
* Why is the "GOOD" status being printed? Is it just to avoid printing an empty list? Can't I just use .empty() to see if the list is empty and skip printing?
* Should Group damage and Group status inflictions follow the same approach, meaning they are applied against those hit instead of front-to-back?
* Make group attacks a little more distinct from Single target attacks
* Add Variant skill to each monster family, allowing a roll to gain one of them when a player transforms into it
* Consider random stat boost to Monsters, perhaps +1-3 in each stat when transforming?
* **Pre-battle Healing**:  Create module for healing. If in Python (probably preferred), bring in Players sheet and ask for Healing command (and healer in case of a spell). May be easier to create a pre-battle healing sheet in Battle Log. Output into text file the Character Name and Current HP, printing all commands used by the end

### FIXED BUGS
* Group attack "missed" message does not count misses from rolls that don't hit (lines 857-858)
* Group damage is not going front-to-back; it is going against initiative score (line 943)
  - FIX:  Capture position from target.position after running frontOfGroup. Add "and combatants[who].position ==" logic to line 943. Increment position after incrementing num_hits
* Remove debug message in affectStat function
* Make affectStat work for stats that aren't AGL