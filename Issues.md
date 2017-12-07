
## Known Issues:

1) Countdown stops after it reaches 10 seconds because our criteria is that when tens and ones both = 0, the alarm starts, and from 10 to 09, there is a tiny moment where both are 0.

2) Reset sometimes takes multiple tries to work. There doesn't appear to be a pattern. Patterns hypothesized: after code is entered correctly, after code is entered incorrectly, after countdown reaches 0 and the alarm starts, in armed state, during countdown.



## Possible Solutions:

1) Tried adding a signal to detect the first set of matching zeroes (signal goes from 0 to 1 when this happens), then alarm can only go off if the signal is 1. Tried adding 