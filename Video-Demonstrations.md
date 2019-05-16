## Locker Without Keypad 
This video is a demonstration of our final design where the app controls everything with the locker and the keypad is no longer needed. As you can see from the video, if you do not have a locker you press the button to receive an available locker. The locker will give you a code to access the locker later, and then you can reserve the locker so that no one can take it. Proving the locker is reserved, the yellow LED will light up and a picture of a lock will pop up. There is no need to have a verification code because only you can access it through the app. Next, you can see pressing the lock button from the app will cause the servo to close and pressing the unlock button will open the servo.

After you head back to the main screen, you can type in the locker you have already been given. In this case, he has been given locker '1' so he types in 1 and then is prompted to type in a code. Using the code given earlier, you can gain back access to your locker. Once again, you can lock and unlock the locker directly from the app. After you log back out, any item left in the locker will be detected by the pressure sensor and will set off a buzzer to notify the user they have forgotten an item.

[Here](https://youtu.be/KFetxKEPN10) is the link.

## Locker With Keypad
This is an earlier design of our Locker Reservation System where the keypad and app are both being used. First, you press the reserve button to reserve your locker. The yellow LED will light up showing you have reserved the locker, but the red LED will also light up until you verify that it is your locker. To verify your locker, use the keypad to type in the random number password that was displayed on the LCD screen. Once the locker is unlocked, the green LED will light up and the red LED will turn off showing the locker is now open. Next, you can press '#' to set a new password. If you do not set a new password, the random number will be kept as your password. 

After you are set on your password, you can press 'A' to close your locker. Then, type in your password to open the locker. If the locker is kept open for more than five seconds, it will automatically log you out and require you to reserve the locker again. Although we used five seconds, a longer timer could be used in a real life setting. Also, once you are logged out only the red LED will be turned on and the LCD screen will read "Reserve locker from app." Just as before, the pressure sensor is used to detect a forgotten item.

[Here](https://youtu.be/0PZI6nbV1o4) is the link.

## Circuit Diagram
![](https://github.com/bohlscf/Locking_Reserve_System/blob/master/SmartLocker_circuitdiagram.PNG)