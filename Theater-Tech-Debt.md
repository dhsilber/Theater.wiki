* For any new type of entity:
  1. Create test. `VenueTest.kt` is currently the best one to steal from.
  1. Create entity.
  1. Add to `Startup.kt`
  1. Create `draw()` function and add to `drawContent()`.
  1. Create `drawSvg()` function and add to `drawSvgContent()`.

* SVG drawing needs to be streamlined - likely needs a class to gather up all the bits of data required to make an element
* In general, testing of drawing stuff is lacking.
* Luminaire `type` needs to match a luminaire-definition name.
* Luminaire missing various attributes sets error state, but what do we do with that information?
* There ought to be a more streamlined way of dealing with parsing XML element attributes into TheaterPlot entities.
* I don't know how to test the color of a Composable.