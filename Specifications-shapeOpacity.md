## Motivations
Setting the opacity of shapes is a classical feature that latexdraw does not support yet. This feature is now supported by pstricks and tikz.


## Implementation details

The opacity is already part of the model. The opacity concerns the containment, the border, the shadow, etc. The instrument BorderCustomiser must provide a new widget (a spinner from 0 to 100) to define the level of opacity.

The pstrick code generated must generate a new parameter opacity that goes from 0 to 1 included.

The pstrick parser must parser this new parameter. A value out of [0,1] must be ignored.

The SVG parser must support the attribute opacity.

The SVG serialiser must save and load the opacity. 


## To check

Maybe pstricks and tikz support both the opacity of the border and the filling of shapes. In such a case, the SVG parser must support the parameter stroke-opacity and fill-opacity.
