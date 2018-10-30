Welcome to the hutch wiki!

# Software

## Python Script

The python script is responsible for getting the game state and giving commands to the Arduino via serial when interesting events happen.

## Arduino Sketch

The Arduino sketch is responsible for controlling the LED strip, receiving serial commands, and responding accordingly. If it is powered on but not in an active game, it should, after some time, display an attract animation. Otherwise, the general flow of animations should be as follows:

    startup
    waiting/attract
    joined lobby/game
    game countdown
    game start
    ** in game events can happen in any order **
        shoot (could be too annoying)
        flashbanged
        smoked
        fire
        taking damage (need to think about how this might blend with other animations)
    round won/lost
    halftime
    game won/lost