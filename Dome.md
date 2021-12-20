# Ascom Dome

This page will help you to understand how my dome is working.


My dome is actually a rolling roof, so no sync or slaving operation are implemented and I have no way to develop and test.


For my motorization I choosed a sliding gate motor, for this reason my Dome need 4 gpio to work:

- Open Input
- Close Input
- Halt Output (for stop the motor in case of emergency)
- Start Output

Having only the Start output I cannot decide in wich direction go, but:

- If the roof is open, after a start signal it will close (obviously)
- If the roof is closed, after a start signal in will open (obviously)
- If the system is powerd up, or an Hlat signal will be sended, and the roof is in a middle position without a Close or Open input switch, you don't have to care 🥇 cause if you want to open, and the motor go to the closed position, another start signal will be sended to open the roof 👓 if you want to open or close, and the roof go in the other side, anoter start signal will be sended to reach the desiderate position (just 1 time, I don't like play ping-pong with my roof)

- During the moviment a timer will count the second, when the timeout is reached and HALT signal will be sended, the timeout time is adjustable from the browser at the bottom of the Dome page.
