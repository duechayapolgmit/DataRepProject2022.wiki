# Getting Started
To start the app,
* Run "npm build" on the app folder ("mcc-stats")
* Navigate to the "server" folder of the app and type in `node server.js`.

Once the server is started, type in `localhost:4000` to access the server. The app should look like this:
![image](https://user-images.githubusercontent.com/80680751/210175685-758a2dff-daae-4437-917a-cfb68f554d56.png)
On the top of the navigation bar, there are three options:
* Event: display the statistics of an event.
* Player: look up a player's tournament history.
* [Admin](https://github.com/duechayapolgmit/DataRepProject2022/wiki/Admin:-Backend-page): access the backend of the app. This is where the create, update, and delete functionalities are located. The guide for this option (and the backend) can be found [here](https://github.com/duechayapolgmit/DataRepProject2022/wiki/Admin:-Backend-page).

# Event Page
Once clicked on the "Event" tab, the user would have to select an event that the user wants to see. There are currently two options: MCC 26 and MCC 28. To view an event's statistics, click on one of the options:
![image](https://user-images.githubusercontent.com/80680751/210175893-81d19817-57de-46c8-a602-6735a158a336.png)

The app would then display an event's statistics (including ones added/edited in the backend) for each player (placements, team that they were in, player name (with image), and points that they gained)
![image](https://user-images.githubusercontent.com/80680751/210175959-7bcf2c44-ee06-4836-8ca9-5519886e3d6d.png)

# Player Page
Once clickec on the "Player" tab, the user would have to enter a player name that exists on the database. (Player database) If that player does not exist, it will return a pop-up alert, telling to enter the name again. 
![image](https://user-images.githubusercontent.com/80680751/210176041-ebf66354-f1c1-45a1-87f1-d17bc31a8f87.png)
![image](https://user-images.githubusercontent.com/80680751/210176056-58f5a2e6-38f3-4b52-a0f4-9cb8dc35b4bf.png)
(if user enters invalid name)

Otherwise, it will return the players' statistics for each event that they are in. For example, if the user were to typed in "Purpled" in the input box:
![image](https://user-images.githubusercontent.com/80680751/210176120-42933fc5-f82b-40e5-9cbd-e1ccd3accdd4.png)