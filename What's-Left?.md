v1.0
* Write to Excel
* End battle calculations (gold, meat, stats, skills)
* Status attacks (all)
* Impact of all status effects
  - No damage to STON characters
  - Poison reduces STR by half for counterattack calculation purposes
* Dealing with additional effects (e.g. barriers from shields)
* Critical hits
* Accounting for elements on attacks (weaknesses, increased damage)
* Counter abilities (counters, reflects, nullifiers)
* PC actions are ineffective if target is gone
* Surprise / Warning
* Running
* Weighted (i.e. front-most) vs equal (i.e. random target) attacks

v1.1
* Print character sheets
* Rebuild resist approach. Execute it after skills are determined, add it to the class as a list (like targets), and update the formula to look for both that list and the barriers, then calculate against that. Will remove hundreds of loops per battle
  - BuildResistances takes the beginning of CheckResistances to build resists immediately after skills are pulled from the sheet. Should not require attacker command info
  - Revise CheckResistances to run against attacker command and the defender's resist list. Add barrier in (and run complete evaluation of the barrier as well)