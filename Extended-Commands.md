Since Commodore Basic V2 is limited compared to other languages,
when it comes to graphics, music, etc, some extended commands have been added to help for those that want to code in Commodore 64 basic
and environment, but still want have a few "modern comforts" available.

The Extended commands can be seen, as commands that would normally come in a cartridge, and expand the Commodore 64.
Some of these are Final Cartridge, Power Card ridge and Simon's Basic.

The extended commands are not copied from any other cartridge, but new re imagined commands instead.

# General Extended
## XON
Turn on Extended commands.

## XOFF
Turn off Extended commands.

## HELP
List Extended commands.

# Disk

## DIR
Read the directory, but do not destroy the basic listing.

## DELETE
Delete a file.

## DISKLABEL
Set the label of the disk to the desired name.


# Programming

## SEEK SearchString
LIST all lines which contains the specified search-string.

## PANIC
Return the screen mode to readable text.  In case you got stuck with unreadable text, or in hires mode.

## DEBUG
Same as the print command, but the output goes into the debugging console.

## UNNEW
When you did a new command, and just realized you should not have.

## RENUMBER _StartLine,_Step
Change line-numbers in your program

## REFORMAT
Normalize spaces inside your program

## RESET
Reset the basic emulator

# General

## TURBO
Put the emulator in turbo mode. Your program should be approx. 50x faster.
Tip: The cursor will flicker quicker when in Turbo mode, so you will be able to tell quickly when in editing mode.

## SYNCTIME
Synchronizing the time of the emulator with your host computer.  By default, 00:00:00 is set to the time the emulator was started.

## WJIFFY
Slow down turbo mode, and wait for the next loop-jiffy to expire.
Only use for "Lazy Timing", since a loop-jiffy is approx 1/50th of a second, but this may not be accurate.

## SLOW
Put the emulator in normal mode. (ie. exit Turbo mode).

## PATH _X1, _Y1, _X2, _Y1, _Progress, _XOut, _YOut
Returns a point on a hypothetical line, between beginning (_Progress=0) and end (_Progress=1).
_XOut and _YOut are output parameters, and must be variables.

# Text & Bitmap commands

## MODE _Mode
Select between the different text and graphics modes.
* 0 - Text mode, mono color
* 1 - Text mode, multi color
* 2 - Hires, mono color
* 3 - Hires, multi color

## COLOR _RegisterIndex, _ColorIndex
Set the color registers to a specified color index.

Examples:
* COLOR 0,1 : REM SET BORDER TO WHITE
* COLOR 1,0 : REM BACKGROUND COLOR TO BLACK

The colors that can be set this way are.
* 00 - Border color
* 01 - Background Color
* 02 - Background/Multi Color #1
* 03 - Background/Multi Color #2
* 04 - Sprite/Multi Color #1
* 05 - Sprite/Multi Color #2
* 06 - Sprite color 1
* 07 - Sprite color 2
* 08 - Sprite color 3
* 09 - Sprite color 4
* 10 - Sprite color 5
* 11 - Sprite color 6
* 12 - Sprite color 7
* 13 - Sprite color 8

## BORDER _ColorIndex
Set the border color.  This is equivalent to COLOR 0,_ColorIndex.

# Text screen commands

## CLS
Clear the screen

## PEN _ColorIndex
Setting pen color to the specified color index, between (0-15).

## PENPOS _PenX, _PenY
Setting pen position to the specified x,y position.


## CHAR _X, _Y, _CharCode
Change a character on the screen to character with _CharCode

## CHAR( _X, _Y )
Retrieve a character code from the screen on position _X, _Y

## CHARCOL _X, _Y, _Color
Change a character color on the screen to color _Color

## CHARCOL( _X, _Y )
Retrieve a character color from the screen on position _X, _Y




## Bitmap screen commands (Hires)