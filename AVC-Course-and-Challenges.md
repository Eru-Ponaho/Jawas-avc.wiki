I'm having trouble getting a photo uploaded at the moment. It was simply a picture of the AVC map with 5 points marked where we will run into issues

**Point 1: Using Wi-Fi to Open a Gate**
We will need to somehow transmit code to the motor that controls the gate, SSH'ing into the what controls it if it has an RPi. If not, simply transmitting the code it needs may work.

Looking at the gate it seems to be a simple motor. So the issue here is how we control it

The skeleton code provided by Arthur may be of use here

`extern "C" int connect_to_server( char server_addr[15],int port);`

`extern "C" int send_to_server(char message[24]);`

`extern "C" int receive_from_server(char message[24]);`

**Point 2: Navigating Crossroads**
This seems more simple then it really is. Because once you hit a crossroad, if you do not navigate it correctly the first time then you will end up hitting the same crossroad and repeating. We can try to either set the code so the AVC chooses to go straight through

Or we can have it choose to go to one side. IE left, so it takes the right path, turns around at the dead end, then picks the next right path which will take it back along the route we need it to follow

What may be an issue is the first, smallest crossroad where the robot needs more room to turn around then it is allowed so it may get trapped. If we pick to have it go straight while there is an option to we will solve the first 2 crossroads

Then we can either have it go left or right if there is no straight path. Which will solve the next two crossroads

**Point 3: Hitting a Deadend**
This seems rather straight forward, simply having the AVC reverse and turn slightly, before repeating. While ensuring that the camera still reads the white line. This has its own problem of getting the AVC to stop. Since there is only 1 type of dead end, perhaps we can have code that will turn it 180 degrees upon hitting a deadend, then continuing along its path

The issue here will be getting the AVC to turn around in a timely manner, and to find the line again before continuing along the correct path

**Point 4: Changing from Line Following to Navigating the Maze**
Adding a little to the deadend code, using something like an If statemet. Such as;

if(//robot hits deadend// && //Medium range IR sensor has reading){
    AVC continues forward
    AVC uses only IR sensor to navigate
    Camera turns off
} else {
    AVC turns around
    AVC continues to follow the line
}

**Point 5: Navigating the Maze**
Remembering the maze mouse program we had to do in Comp in week 1/2, my initial idea for navigating the maze would be using a sensor mounted on the side of the AVC and following one wall until it reaches the end