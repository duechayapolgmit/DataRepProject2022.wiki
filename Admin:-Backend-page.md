# Navigation

Once clicked on the admin, the user would be given an option to login to the backend, with a username and password:
![image](https://user-images.githubusercontent.com/80680751/210176339-13e8ddcd-ab65-4a7a-9010-eaa6ef6277e9.png)

In this case, the username is `user123` and the password is `123@user`. If the user types in incorrect username or password, it will show an alert, telling the error.

Once in the backend area, there are four options a user can choose from in the navigation bar:
* Add Player = add a player to a specific event
* Edit Player = edit a player's details from a specific event
* Delete Player = delete a player from a specific event
* Logout = Log outs the user and return the main home page
* Home = return the main home page without logging out.

The landing page also provides the same functionality as described above.
![image](https://user-images.githubusercontent.com/80680751/210176523-4ddd3e0d-d2b1-4a61-b774-b10bfcfe8de3.png)

# Add Player
When the user clicks on "Add Player" the user will be prompted in the page to enter the event, placement, team, player name, and coins obtained (points) in the event that the player is in (either MCC 26 or MCC 28) Once clicked on "Add Player" button at the bottom of the form, the player will be added to a database (event) specified in the event field.

![image](https://user-images.githubusercontent.com/80680751/210176607-22de05e7-b892-4574-b317-51853d5b67f7.png)

If the player name does not exist in any of the event databases, the player record will be created in the player database, obtaining the UUID from the Mojang API in the process as well. If the player does not exist in the Mojang API, the image in the "Event" page will not show anything.

# Edit Player
When the user clicks on "Edit Player" the user will be asked to select an event and the player name that exists in the event. The user should select the event first before selecting the name of the player. The details of that player in that event would then be shown, in which the user can edit that player's placement, team, and coins (points) that they have in the event.
![image](https://user-images.githubusercontent.com/80680751/210176859-ac5643a2-9b08-471b-94f1-4df09886796e.png)

When finished, the user can click on "Edit Player" to edit the player and return to the admin landing page

# Delete Player
When the user clicks on "Delete Player", the user will be asked to select an event and then the player that the user would like to delete. This will delete the player from the event's database.
![image](https://user-images.githubusercontent.com/80680751/210176894-3334fb7c-9e75-4312-8fa8-ec4dcdaa6928.png)
