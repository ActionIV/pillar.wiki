Might want to explore Tuples or a "command" class for tracking weapon usage (and potentially for calculations). Should only fetch what we need, not the full list.

Need to divide the code more functionally, allowing for multiple battles to be managed for multiple rounds per execution (i.e. create a function for running rounds and a function for loading a battle).

Need to do status checking before launching attacks, both on the attacker and the target (if target is STON or DEAD, don't attack).

Go to 6AAD to see hit chance code. Need to incorporate eventually.

Make sure to continue to allow for manual targets and commands from monsters. Revisit code to validate that the code isn't just written for PCs and not monsters.