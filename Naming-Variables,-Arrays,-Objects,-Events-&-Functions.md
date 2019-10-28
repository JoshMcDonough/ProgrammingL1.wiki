# **Variables**
Variables  

playerXpos, playerYpos, PLAYER_SIZE(Const) 

playerXspeed, playerYspeed 

gameRun = true // this is for running game and game over 

**Array**  

Enemies (old multiple objects for enemy info) 

 

**Object**   

enemyXpos,enemyYpos, 

ENEMY_SIZE (const)
enemyXspeed ,enemyYspeed, minSpeed, MaxSpeed

 

Events 

Keydown // runs keyPressed function  

Keyup // runs keyPressed function 

 

Functions  

Mainloop // runs 60times per second basic runs game 

//if gameRun == true then run all functions inside it 

 

// if gameRun is false then display endgame score and username 

 

playerMove 

// if keypressed == true (eg left_key) 

Then change playerXpos by playerXspeed 

// same applies for vertrical movement by playerYpos and player Yspeed changes needed 

 

makeEnemy 

// get all enemy variables 

// create enemy object that holds variables 

// push enemy object into enemies array 

 

drawEnemies 

//forEach loop through enemies array and draw using drawImg function 

 

moveEnemies  

//forEach loop through enemies array moving changing x and y pos 

// if enemy is out of bottom edge of canvas then move back to top and move down the screen again  

// if touching player then set gamerun to false 


colorRect 

// draws rectangle gets x,y,w,h, color  

drawImg

// draws car, frog or background get the img, x, y, w, h.

textRender

// draws text in top corners and end game text gets the text, c, x, y, font






