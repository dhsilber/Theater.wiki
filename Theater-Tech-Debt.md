As of compose-jb 1.1.1, a bunch of tests fail, where they didn't in 1.1.0

* Pipes look like they are off by a bit on the Y-axis. It's hard to tell until I implement a reference grid.

* For any new type of entity:
  1. Create test. `VenueTest.kt` is currently the best one to steal from.
  1. Create entity.
  1. Add to `Startup.kt`
  1. Create `draw()` function and add to `drawContent()`.
  1. Create `drawSvg()` function and add to `drawSvgContent()`.

* SVG drawing needs to be streamlined - likely needs a class to gather up all the bits of data required to make an element
* In general, testing of drawing stuff is lacking.
* Luminaire `type` needs to match a luminaire-definition name.
* Luminaire location is currently a number. When I again support Truss, I'll need location to be a string so that it can also specify a vertex.
* Luminaire missing various attributes sets error state, but what do we do with that information?
* There ought to be a more streamlined way of dealing with parsing XML element attributes into TheaterPlot entities.
* I don't know how to test the color of a Composable.


Work thought of, but not yet done: 

Currently working on: whatever strikes my fancy

**`Venue`** epic
1. Read Venue information. -done
1. Button to show venue information in box to side
1. Should any of the venue information be editable at this stage?
1. Use venue dimensions to scale **`wall`** coordinates to fit into available drawing space

+Next up: Show rendering of images, even for things that can not yet be manipulated

+Next up: Identify (mark in UI) fields that are in an error state

# `Venue` Epic

## Show `Venue` info

Data should be laid out in a box to the right of the drawing.

I'll need a button to toggle the box in and out of existence.

This step should not attempt to edit data.
