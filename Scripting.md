# Scripting

## Rooms

![notes1-roomscripting](https://user-images.githubusercontent.com/7362750/161618448-0d18a7bb-6526-4cb6-bfaa-be6e7e545f43.png)

This mainly outlines how navigation works. In [Room Standards](https://github.com/navjack/CiemnaStronaRemake/wiki/In-Engine-Room-Standards) I explained how hotspots and regions are to be used. This is how to make them do things. There is an Excel sheet with color coding and notes that I manually update with each addition that I use to keep track of where each hotspot and region goes.

### Regions

![notes1-roomscripting-room5](https://user-images.githubusercontent.com/7362750/161619187-3e0535db-1943-47c2-b434-0dad36f7afef.png)

    function region1_WalksOnto()
    {
      player.EnterRoom(14, 5, 115, eDirectionRight);
    }

Region1 is on the right side of this picture highlighted in blue. This code says that when the player walks onto it we will move the player to room number 14 at 5 pixels from the left of the screen and 115 pixels down facing to the right. Generally this format and exact coordinates will always be used for right room side to left room side travel with regions. The exceptions are rooms that are not full width.

### Hotspots

Hotspots generally do the same function but require different code. In the above screenshot the door is the hotspot.

    function hExit1_AnyClick()
    {
      if (Verbs.UsedAction(eGA_WalkTo))  player.EnterRoom(6, 5, 115, eDirectionRight);
    }

This says that if the player clicks on the hotspot they will walk to the hotspot center and then be moved to room number 6 at 5 pixels from the left of the screen and 115 pixels down facing to the right.