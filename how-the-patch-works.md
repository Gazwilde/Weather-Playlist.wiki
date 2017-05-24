Main Patch 

![](https://github.com/Gazwilde/Weather-Playlist/blob/master/main%20full%20patch.png)

The Patch works by bringing live data from a weather website using a JIT.UIDI

![](https://github.com/Gazwilde/Weather-Playlist/blob/master/web%20adress.png)

![](https://github.com/Gazwilde/Weather-Playlist/blob/master/jit.%20u.png)

How often this data is updated is controlled by a metro that controls a bang. 

![](https://github.com/Gazwilde/Weather-Playlist/blob/master/metro.png)

The data is then unpacked and the data for each parameter is displayed. 

![](https://github.com/Gazwilde/Weather-Playlist/blob/master/temp%20hum.png)

The three parameters used for this patch are:
* Temperature 
* Humidity 
* Wind speed

The data coming from each of the parameters is divided by 10, then sent to three number box. After the number boxes, the three numbers are added together and sent through a Inlet to the Player patch

![](https://github.com/Gazwilde/Weather-Playlist/blob/master/numbers%20into%20player.png)

Player Sub Patch

![](https://github.com/Gazwilde/Weather-Playlist/blob/master/full%20sub%20patch.png)

Upon entering the sub patch the number goes through a bang that can be accessed from the presentation GUI. this allows the user to change the song if it is repeated.

![](https://github.com/Gazwilde/Weather-Playlist/blob/master/GUI%20Bang.png)

This Final number is then fed into the player which played the corresponding song 

![](https://github.com/Gazwilde/Weather-Playlist/blob/master/player.png)

Songs can be added to the play list by dragging and dropping them into the Player.
Before dragging them in they need to be scored on how they relate to different weather.

![](https://github.com/Gazwilde/Weather-Playlist/blob/master/scoring%20.png)



Presentation Mode

![](https://github.com/Gazwilde/Weather-Playlist/blob/master/Screen%20Shot%202017-05-24%20at%2021.18.23.png)

The presentation mode is the user interface GUI. This controls the the Application. In the GUI there is on/off top left, Volume top right, volume level centre, playlist bottom left and the bang to change song bottom right,