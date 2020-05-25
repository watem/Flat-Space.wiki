The Smart Load system by default runs on the yearly tick. This can be changed in your game settings at any time. Be warned that lowering this time will likely cause your game to run slower since everything is more likely to unload, it will have to reload and recalculate more often. (eg setting it to be a month when it takes a month to ferry resources across systems will mean that the game will unload and fully reload that system every month.)<br>
setting this to be too long will make it more likely that you will run out of memory, so be sure to balance it well.

### Yearly Tick Checking
When the smart load system is run, it checks the last loaded date of each loaded system. If it was before the last run date, then the game unloads that system. (note that a system is only unloaded on the check tick.)<br>
Then each colony has the last loaded date of its system updated to the current date. <br>
Then each fleet is checked. If the fleet counts as a stationary probe, it is ignored, otherwise it also updates the last loaded date of its system. <br>
Finally, the last run date is updated to the current date
### Unloading
If a system is marked to unload, the current date of the system is updated, and then it is saved to a temporary file. If it remains unloaded until an actual save, then it is saved into the system file on the full save, and the temporary file is cleaned up. The temporary file represents the most recent updates, and in the case of a crash or other unexpected behaviour where the game quits without saving, it won't update the previous save file which would cause further problems. When the game is started, it also cleans up this temporary file to prevent them from accidentally being loaded into your game again. 

### Loading
When a colony is created, in the process, the last loaded date of its system is updated.<br>
When a fleet enters a system, if the system does not exist, it is generated. If the system exists, but is not loaded, it loads from the temporary source if available, otherwise it loads from the system file. It then calculates the time between the current date, and the last loaded date, and updates the system to match where it should be. If the system exists and is loaded, then no additional steps are needed.<br>
After the above steps are taken, the last loaded date of its system is updated.



### Future hopes
it may be possible that when the system detects that it is out of memory, that it will try to run the Smart Load system and unload as much as it can before trying to do its task again.
