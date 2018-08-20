Might want to explore Tuples or a "command" class for tracking weapon usage (and potentially for calculations). Should only fetch what we need, not the full list.

Need to divide the code more functionally, allowing for multiple battles to be managed for multiple rounds per execution (i.e. create a function for running rounds and a function for loading a battle).

Consider breaking each status into its own category instead of creating another list for status tracking. It would allow for easier hierarchy (death > stone > stun > conf, and so on) and allow for isPoisoned() style functions.

Need to do status checking before launching attacks, both on the attacker and the target (if target is STON or DEAD, don't attack).

