
## Known Issues:

1) Countdown stops after it reaches 10 seconds because our criteria is that when tens and ones both = 0, the alarm starts, and from 10 to 09, there is a tiny moment where both are 0.

2) Reset sometimes takes multiple tries to work. There doesn't appear to be a pattern. Patterns hypothesized: after code is entered correctly, after code is entered incorrectly, after countdown reaches 0 and the alarm starts, in armed state, during countdown. Tried double-checking state paths to see if there was a missing link, but couldn't find one.

3) We were unable to integrate the VGA with the main code. We tried adding a "word" signal that would connect with the VGA controller code which would display "disarmed" when 0, and "armed" when 1. We also tried adding an output that linked to that variable instead (at Kevin's suggestion). Each time we ran the program, the main system wouldn't work in any way.

4) Was unable to figure out the text generator for the VGA display so used object display. 

## Possible Solutions:

1) Tried (in various ways) adding a signal to detect the first set of matching zeroes (signal goes from 0 to 1 when this happens), then alarm can only go off if the signal is 1. Would need to improve this way or come up with another way to ignore the first set of matching zeroes.

2) Current "fix" is just to flip reset until it works. Reset has priority over the states, so I'm not sure why it doesn't always work. 

3) 

4) Need to create a block schematic components for the font ROM, character generator, and character memory and connect to VGA controller and other components currently in the design, since the top level is controlled by a block diagram schematic. 



