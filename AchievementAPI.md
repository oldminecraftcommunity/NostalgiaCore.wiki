# AchievementAPI
### Changelog
- PMMP 1.3.11 (API 11) - Introduced

API for registering achievements. Unlike other APIs most of the methods here are static, making it not required to have instance of AchievementAPI to use it. 

## Functions
### static `addAchievement(achievementID, achievementName, requires = [])`
* <b>Description:</b> Registers an achievement
* <b>Return:</b> `true` if the achievement was added successfully, `false` otherwise.
* <b>Arguments:</b>
  * **mixed** `achievementID` - id of the achievement. Must be a valid array key. **It is recommended to use string as id for achievement.**
  * **string** `achievementName` - name of the achievement
  * **array** `requires` - array of achievement ids that are required to be unlocked for player to be able to get the achievement.

### static `grantAchievement(Player player, achievementID)`
* <b>Description:</b> Gives some achievement to player
* <b>Return:</b> `true` if the achievement was granted, `false` otherwise
* <b>Arguments:</b>
  * **Player** `player` - player who gets the achievements
  * **mixed** `achievemenetID` - id of the achievement

### static `hasAchievement(Player player, achievementID)`
* <b>Description:</b> Checks does a player have some achievement
* <b>Return:</b> `true` if the player has the achievement, `false` otherwise
* <b>Arguments:</b>
  * **Player** `player` - player to check
  * **mixed** `achievemenetID` - id of the achievement

### static `broadcastAchievement(Player player, achievementID)`
* <b>Description:</b> Broadcasts the achievement to the chat. If the achivement exists, the function will call [[achievement.broadcast|Events#achievement.broadcast]] event.
* <b>Return:</b> `true` if the achievement exists, `false` otherwise
* 
  * **Player** `player` - player to check
  * **mixed** `achievemenetID` - id of the achievement

### static `removeAchievement(Player player, achievementID)`
* <b>Description:</b> Removes the achievement from the player
* <b>Return:</b> nothing
* <b>Arguments:</b>
  * **Player** `player` - player to check
  * **mixed** `achievemenetID` - id of the achievement
