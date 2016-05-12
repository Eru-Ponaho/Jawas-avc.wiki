**Summary of code**
=================
Refer to Master_Code.c when reading line numbers(that code isn't quite up to date but gives enough of an idea hopefully.
Network
---------
Lines 42-51 
* 44  connects to server (String ip, int port)
* 46  sends "Please", which causes the server to send the pi the password
* 49  initialise the array[message] to store the password
* 50  uses the receive_from_server() method to store what was received into the array[message]
* 51  uses send_to_server() to send password to the server which opens the gate

PID
-----
Lines 53-64
* 53  sets the base speed of the robot.
* 54  sets the constant of proportionality. This affects how much difference the proportional error makes to PID
* 65  is the start of the robot's infinite loop.
* 67  first thing that happens in the loop is a picture is taken.
* 68  initialises an array called white of length 320, which is the width of the picture
* 69  "value" is the variable which is set to the colour of a pixel every time the for loop goes round.
* 72  The start of an important for loop. The loops is of length 320 because it acts on every pixel across the image.
* 73  this is what draws a red line across the image for debug purposes. The loops sets each pixel across the image at a certain height to red. Has no impact on the program.
* 74  Each time the loop goes round it takes the value of the colour of the pixel and puts it in the "value" variable temporarily.
* 75-80  compare the value currently in "value" to a threshold. Our threshold right now is 100. If above the threshold that pixel's corresponding slot in the array "white" is set to a one. Otherwise it's set to a 0. 
* 82  End of the for loop. Once this loop is done we should have an array of 1's and 0's that represent where the line is.
* 85  The start of the error processing. First sets "e," the error value for 'P' in PID, to zero.
* 86  initialises sum variable.
* 87  for loops that goes through for each pixel in the image width(320)
* 88  Increases sum by (i-160) ONLY if the pixel is seen as "white", because when the pixel isn't white, the white[i] value is 0, so 0 is added to the sum. (i-160) is (how far the pixel is away from the left - half the image width)
* 91  this line should really be: e = sum*kp, which scales 'sum' by the constant of proportionality kp. This changes how much sum affects the error
* 92  Sets the left wheel speed to base speed + the proportional error value. This should make the robot turn an amount depending on how far from the line it is.
* 93  Similar to the left wheel, but *-1 because this wheel turns in the other direction.
* 94  Prints the left wheel speed so we can check it.
* 95-96  These lines are what actually makes the wheels turn. 1 corresponds to the left motor, 2 for the right motor.
* 101  Shows the picture the pi is reading to a screen. But usually we don't have the screen connected of course.
* 102  The sleep command should actually be 100000, which is a 0.1 second delay.
* 103-107  A for loop from the skeleton code. We don't actually need this as far as we can tell.
    
Other code
-----
* 55-58  initialise hardware things
* 110-112  stops hardware things 