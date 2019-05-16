## Design Before the App
A few tasks that we completed for our original design was:
* Weipeng built our basic locker out of legos and app.
* Charley used a servo motor to create a way to lock and unlock our locker.
* Charley created the original keypad design which allowed the user to reserve the locker, verify their reservation by a preset password, lock and unlock the locker, set a new password and reset their guess.
* Three LEDs showed whether the locker was reserved and if the locker was open. 

One of the problems we faced during this step was the 'A', 'B', 'C', and 'D' on our keypad stopped working so we were forced to adjust our code. As a quick fix, we used '0' as the way to close the locker and reserve the locker. This first system had some flaws, besides the fact that the app was not working yet. First, we could not unreserve the locker, so the locker could only be used once. Another flaw was that the locker did not generate a random number which meant you had to know the preset number to unlock the locker.

## Design With the App
Our app design started out as a website created by Hao from the ESP 12E board where you could turn on and off LEDs from your phone. The main problem we faced here was sending the reserved information from the ESP 12E to the Arduino Uno. The solution we used was directly connecting a wire to the analog input of the Arduino to determine if the locker was reserved. Next, Weipeng created an app where you could reserve and unreserve the locker. Later on, improvements were made to the app where the user could select whether they already have a locker or want to reserve a locker, and Weipeng changes the UI, the app will give you an available locker instead of finding a locker from the list. Another improvement about App is Weipeng uses a lot of images when you press the bottom so you will understand what is the function of that bottom. Also, a feature was added where you could open and close the locker from the app after you have verified it from either the app or keypad.

Some of the other improvements we made were:
* Adding an LCD to display outputs which also required us to start using an Arduino Mega.
* Using a pressure sensor to detect when objects are left.
* Generating a random number to use as the passcode.
* Creating an automatic logging out system after a certain amount of time.
* Build a better UI to save Users' time.

A few problems that we faced along the way was:
* Generating and displaying a random number.
* Correct messages being displayed on the LCD.
* Although we attempted to compact our design to a PCB, we were unable to get it working.
*
![Here is the picture](https://github.com/bohlscf/Locking_Reserve_System/blob/master/PCB%20Design.jpg)

## Next Steps & Unsolved Problems
Some improvements that we could have made if we had more time would be to:
* Send the random number passcode to the app or generate it from the app.
* Have the option of using the app or keypad to open locker.
* Change the passcode when you lock in and reserve the locker.

**Here are a few problems that we could not find solutions for:**
Let the passcode from the Arduino equal to the passcode on the app.
Send the passcode to the website to record that instead of a constant passcode.