# **Variables** 

playerXpos, playerYpos, PLAYER_SIZE(Const) 

playerXspeed, playerYspeed 

gameRun = true // this is for running game and game over 

leftKeyPressed = false
rightKeyPressed = false
upKeyPressed = false
downKeyPressed = false
startingPos = true

lives, level


# **Array**  

cars (old multiple objects for car info) 

 

# **Object**   

carXpos, carYpos, 

CAR_SIZE (const)
carXspeed , carYspeed, minSpeed, MaxSpeed

 
# Events

Keydown // runs keyPressed function  

Keyup // runs keyPressed function 

 

# **Functions**  

Mainloop // runs 60times per second basic runs game 

//if gameRun == true then run all functions inside it 

 

// if gameRun is false then display endgame score and username 

 

playerMove 

// if keypressed == true (eg left_key) 

Then change playerXpos by playerXspeed 

// same applies for vertrical movement by playerYpos and player Yspeed changes needed 

 

makeCar 

// get all enemy variables 

// create enemy object that holds variables 

// push enemy object into enemies array 

 

drawCar 

//forEach loop through cars array and draw using drawImg function 

 

moveEnemies  

//forEach loop through cars array moving changing x and y pos 

// if car is out of bottom edge of canvas then move back to top and move down the screen again  

// if touching player then set gamerun to false 


colorRect 

// draws rectangle gets x,y,w,h, color  

drawImg

// draws car, frog or background get the img, x, y, w, h.

textRender

// draws text in top corners and end game text gets the text, c, x, y, font






