For some reason, when I tried to plug in my arduino I found that it would not power up when I had wires plugged into the 5v and ground pins. 

After some fiddling around, I discovered that the ultrasonic sensor was somehow either drawing too much power or causing a short or something. I mounted it directly to the breadboard and the problem went away, leading me to think that the problem must have been somewhere in the 4 pin connector that I soldered.

After solving this issue I immediately ran into another roadblock. When I tried to upload the code that was posted on the webpage, the upload kept failing and I got this error message:

Arduino: 1.6.9 (Mac OS X), Board: "Arduino/Genuino Uno"

/var/folders/tx/kl9rr6_51cb0bxg6v_10khwm0000gn/T/arduino_modified_sketch_290901/sketch_jun13a.ino: In function 'void loop()':
sketch_jun13a:41: error: 'measureDistance' was not declared in this scope
   distance = measureDistance();
                              ^
sketch_jun13a:47: error: 'goForward' was not declared in this scope
     goForward(100);
                  ^
sketch_jun13a:56: error: 'turnLeft' was not declared in this scope
       turnLeft(50); // turn left for 50 milliseconds 
                  ^
sketch_jun13a:63: error: 'turnRight' was not declared in this scope
       turnRight(100); 
                    ^
sketch_jun13a:77: error: expected '}' before 'else'
        else if (leftDistance > rightDistance ) {
        ^
sketch_jun13a:88: error: 'goForward' was not declared in this scope
       goForward (200);
                     ^
exit status 1
'measureDistance' was not declared in this scope

This report would have more information with
"Show verbose output during compilation"
option enabled in File -> Preferences.

I was unable to test anything because I could never successfully upload the code to arduino.