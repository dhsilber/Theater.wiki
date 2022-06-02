There are various coordinate systems in use within ***Theater***.

## Point

A generic representation of a point in three dimensions.

## VenuePoint

Represents coordinates relative to the origin of a venue, which is in the top left corner of the drawing.

**Wall** & **Proscenium** are relative to the **Venue**.

## StagePoint

If a venue includes a stage with a proscenium, it is convenient to use the center of the proscenium opening (at floor level) as
the origin for anything which is stage-centric. Also, y values increase as one goes upstage.

**StagePoint** provides its location as a **VenuePoint**, offsetting it by the **Proscenium**'s location if one is defined.

**Pipe** & **SetPiece** use **StagePoint** coordinates.




