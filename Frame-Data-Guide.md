## What Do All These Numbers Mean?!
Frame data can be complicated. Really complicated.  
Luckily, there's this handy guide to help you understand the complicated stuff!  

_This is an explanation of the format used in the FAT frame data._

( 🚧 Under Construction 🚧 )
***
### _For Startup Frames_
*** 
- _x + y_: 
  - 'x' is the number of startup frames for the first move 
  - 'y' is the number of startup frames of the second move

- _x * y_: 
  - 'x' is the number of startup frames for the first **part/hit** of the move
  - 'y' is the number of startup frames for the second **part/hit** of the move

- _Run + x_ or _Step + x_:
  - Abigail and Kolin have follow-up moves that can be cancelled into after a certain point.
  - 'x' is the number of startup frames for the follow-up move.
  - The 'Run' or 'Step' refers to the number of frames before you can cancel into the follow-up move.

***
### _For Active Frames_
***
- _x (g) y_:
  - 'x' is the number of active frames for the first hit of the move
  - 'y' is the number of active frames for the second hit of the move
  - 'g' is the gap (in frames) between the hits (x and y)
  - This repeats for moves with more than 2 hits
    - e.g. Chun-Li's "Hyakuretsukyaku LK"/"Lightning Legs LK" has "2(5)2(6)2(6)2" active frames. This means there are 2 active frames, then 5 recovery frames, then 2 active, then 6 recovery, 2 active, 6 recovery, and 2 active frames.

- _x * y_:
  - 'x' is the number of active frames for the first hit of the move
  - 'y' is the number of active frames for the second hit of the move
  - There is no gap between x and y.