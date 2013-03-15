
## Motivations 
Many graphical editors allow to move the camera of the scene using the pointing device (middle button of the mouse, etc.). This useful must be implemented in latexdraw. This implementation is quite easy.

## Behaviour
The process starts when the user does a pressure using the middle button of the mouse onto the drawing area.
The process can start only if at least one of the two scrollers is enabled. 
When the process starts, the cursor must change to show a 'hand' cursor. 
When the process stops, the standard cursor must be used. 
The process stops when the middle button is released. 
The process produces an action that moves the camera. 
Such an action is produced only if the pressure point (p1) differs from the release point (p2).
The translation vector is: (p2.x-p1.x, p2.y-p1.y).
Moving the camera using the hand means that the current scene is translated using this translation vector.
When the translation reaches the X or Y limit of the drawing area, this last is not extended but the translation stops in the concern axis (X or Y).
The action of move the camera cannot be undone and must not be keep in memory. This feature must be part of the instrument Hand. So, it is not possible to perform this process when the pencil is selected. 
Pressing with the concerned button must not select a shape or have a side-effect on an elements of the drawing (e.g. it cannot select and move a handler).


