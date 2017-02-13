# Steps to perform

## Before the competition starts
- Admin creates teams and assigns them to competition.
- Admin distributes the secret keys to teams

## JAR file upload (at any time, JAR files overwrites old version)
- Team upload JAR file, JAR file will be placed in /uploads named **TEAMNAME**.JAR
- Check JAR file:
   - Check for packagename: nl.saxion.TEAMNAME (for example nl.saxion.ehi1vsa1)
   - Check if the packagename matches the teamname that submits the JAR file (to avoid collisions)
   - Read all files in the JAR file
   - Read team file and count the number of robots (must be 4). 
   - Check if the robot classes exists (robotnames suffix can contain *, which needs to be ignored)
   - Check if the robocode version matches 1.9.2.6

- 
## EVERY WEEK