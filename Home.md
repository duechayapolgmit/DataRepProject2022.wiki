# Welcome

Welcome to the Wiki of the project for Data Representation and Querying! (MCC Stats)

Developed by Chayapol Hongsrimuang (G00388741)

To see the user guide, click the wiki tab on top of the page!

# Background and About
This project is aimed to show the statistics of each event and player from a Minecraft tournament, MC Championship (MCC), from their teams to players' points (named as "coins" in the tournament).
All the initial dataset are from the tournament, with two databases dedicated to showing the tournament's 26th and 28th main events. Another database is also created to handle player data in the tournament, containing a Minecraft UUID to be used to request another external API to display a player's picture besides their name.
In total, there are 3 databases created for this project:
* MCC 26
* MCC 28
* Player Data

The app also requests 2 external APIs as well:

* Mojang API (to request a UUID from a player name)
* Crafatar API (to display the image of a player via the UUID)
