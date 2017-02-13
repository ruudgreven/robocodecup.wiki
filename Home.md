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
 
## EVERY WEEK
Run the script to run the battles. This script will do the following:
- Start the docker image, mount the folder with robots and an output folder
- Generate battle files based on the JAR files (every team against every other team). Use filename <team1>-<team2>. For example: ehi1vsa1-ehi1vsa2.battle
- Run the battle files one by one. Write output and replay files to output folder. For example: ehi1vsa1-ehi1vsa2.txt and ehi1vsa1-ehi1vsa2.br

- Read all the .txt files and create a JSON file with all results for this round. (Use the format as used in battle.js in the model package).
- ZIP this together with the replays to one file

## Add information to site
- Upload the ZIP file to the site.
- Server extracts file and add the json file to mongodb and places the download files in the correct folder.
