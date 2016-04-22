The pixels whiteness value is found by finding the values returned for R,G,B  then dividing it by 3 to get the average value of the 3. So RGB/3 = white value

R: 255, G: 255, B:255  will return 255 which is pure white
R: 0,   G: 0,   B:0    will return 0 which is pure white
R: 180, G: 90,  B: 30  will return a value of 100, which is a dark grey

This will be useful in determining where the white line is with respect to the AVC's position, keeping in mind that the pure white and pure black values are not returned. Instead a demarcation line of ~100 would be sufficient to determine if the pixel is the white of the line or the black of the background

In code it would look similar to this

if(whiteValue > 100){
    *move robot to centre the line*
} else {
    *move the robot in the other direction to centre the line*
}


`take_picture();      // take camera shot`
       `int white = get_pixel(100,56,3);`
       `printf("%d\n",white);`
       `// draw some line`
       `set_pixel(100, 55 ,255,0,0);`
       `set_pixel(101, 55 ,255,0,0);`
       `set_pixel(102, 55 ,255,0,0);`
       `set_pixel(103, 55 ,255,0,0);`
       `// display picture`
       `update_screen();`