Welcome to the cs335-heistgame wiki!

***

#Locations of various structs
##main.cpp
- Button  
> *Rect r* = calls a rectangle struct in fonts.h, this rectangle is the shape of the button  
> *char text[32]* = words on the button (?)  
> *int over* = if mouse is over the button (?)  
> *int down* = if mouse is pressing down on button (?)  
> *int click* = on mouse click (?)  
> float color[3]  
> float dcolor[3]  
> unsigned int text_color  

##main.h
- Treasure  
> *int status* = tells the program whether it's been generated initially or not  
> *int pos[2]* = the x,y position of the object

- Grid  
> *int status*  = unusued?  
> *float color[4]* = unused?  

##lianneL.h
- Player
> *int status* = changes to 1 when playerinit is called  
> *int pos[2]*  = player's position (x,y)  
> int direction = vestigial code from Snake, tells what direction the player is facing  
> double timer = vestigial code, currently unused  
> double delay = vestigial code, currently unused  