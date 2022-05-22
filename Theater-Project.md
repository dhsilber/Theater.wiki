I want to keep track of my thought process as I work through my _Theater_ project.

# Achieve Parity With Old `TheaterDesign`

There are a lot of new things I would like to do with this software, but first I need to get it to be generating SVG drawings
like the old software did.
I am also (mostly) displaying the drawing in the app, but only where it will not slow me down.

The first drawings I want to be able to generate are the overall plan view and the per-pipe detail view.

## 2022-05-16 - SetPlatform & Shape

SetPlatform is a platform that is part of a temporary theatrical set. It should be a child of a SetPiece.

It contains a Shape entity which currently can only be a rectangle, but will likely support circles and polygons at some point.

As part of this, I tweaked how the various points work.

## 2022-04-05 - SetPiece

The next bits of work should be all about drawing better pictures: scaling Canvas drawings, fitting SVG drawings to paper size, displaying Luminaire icons, adding legends, creating drawings showing the details of a Pipe and its contents, creating drawings that show
elevations other than the plan view, etc.

Today, however, I'm a bit under the weather and not up for anything that requires research or real thinking, so I created the entity for `SetPiece`.
A SetPiece collects a bunch of set elements into a single unit.
Until it gets dependents, SetPiece is the simplest possible entity, just a single point, so it was just the project for the evening.

I also converted some tests to use soft assertions where they made sense and am generally moving everything to use AssertJ.
Mostly done are LuminaireTest, LuminaireDefinitionTest, PipeTest, SetPieceTest, and WallTest. I still need to figure out what the AssertJ equivalent to assertIs() is.

## 2022-04-04 - Point enhancements

In preparation for scaling the drawings, added to Point so that it tracks the largest and smallest coordinates.

Make Wall deal in points, rather than x & y coordinates. This leads to a more natural Canvas drawing.

## 2022-03-31 - Parse `Luminaire`

A subset of **`luminaire`** was the first entity I implemented.
Now is the time to fill in the rest of it.

One requirement I can now enforce is that a `Luminaire`'s type needs to match a `LuminaireDefinition`.

I am marking the position of a Luminaire on a Pipe, but not yet drawing in the associated icon. It should be a straightforward thing to do
for the SVG drawing, but I'll need to figure out how to display in the Compose Canvas, the SVG data from a LuminaireDefinition.

## 2022-03-26 - Parse `LuminaireDefinition`

This entity is a bit of a different kind of thing.
They are not drawn themselves, but rather serve as templates when drawing a **`Luminaire`** .

This went totally smoothly - no surprises.

## 2022-03-26 - Parse `Pipe`

This was supposed to be the proverbial slam-dunk. 
I have entities down pat, so creating a new one is a straightforward matter of replicating the pattern of the existing entities.

Except.

Because I was constructing my previous plotfile XML by hand, I had made it easier to work with by making the proscenium the origin for rooms that have one.
This is the first of the entities that uses the proscenium as the origin and now I need to implement a whole lot of new drawing logic. 

Nope. I just need to reorient the pipes by adjusting their base x,y,z numbers based on the location of the proscenium, if there is one.

Also, added AssertJ to project and switched some test files to use more expressive assertions. (E.g. soft assertions and `containsExactly()`)

## 2022-03-24 - Parse `Proscenium`

Reading in the **`proscenium`** entity is straightforward. I took the opportunity to clean up the tests for all the entities.

Made all the numbers be `Float` (some had been `Double`) which simplifies the Compose drawing and doesn't hurt the SVG drawing.

Extracted the per-type-of-entity compose drawing code into `DrawEntitiesCompose`, which has a single function for displaying all of the drawable entities and a draw function to extend each type of drawable entity.

Did the equivalent for SVG (in `DrawEntitiesSvg`), so now both methods of drawing have similar work-flows and it will be easier to keep them in sync.

## 2022-03-20 - Read venue info

Reading in the **`venue`** entity is straightforward. I took the opportunity to clean up the other two entities and their tests.

Application window now uses Venue information as the title of the window.

I suspect I'm going to have to refactor the entities to keep per-attribute error information in order to support the data display and input, but I'm not there yet and I'm not going to borrow that trouble - it might be that when I get there I'll see another way to handle it.

# Button to toggle drawing `wall`s into canvas

Eventually, I'll want each type of drawable entity to have a multifunction control, but let's start small.

## 2022-03-20

Much of this work was already done. I just needed to hoist the state out of `WallButton` and pass it into `Display.display()`.

Lots of this code needs to be cleaned up, but also I don't want to delete the commented-out bits because I am still learning so much about Compose and spending so little time on it. As I use those constructs in the code, the comments I'm keeping as examples can go away.

# Button to generate SVG image.

I'll want the button off of the canvas, so I should make some kind of toolbar/grouping panel to the side.

## 2022-03-19

This required adding the Batik library to allow me to re-enable the existing `Svg` class.

Adding the button and getting it to trigger `Svg.write()` was trivial.
What I don't know how to do is to write a unit test for this functionality.

... I did eventually figure out out to write a unit test for the effects of a button click.
A lot of the compose desktop test assertions are not yet implemented but the thing where it fires off a click event is there.

I likely want to continue trying to find a composable container for a toolbar that is more visually separate from the canvas area.

Committing this change is taking forever because I have discovered a bunch of tests that fail intermittently, depending on what order they are invoked and there is a lot going on in my life that is taking precedence over this project.
I tracked down the syntax to tell the JUnit4 (why is JetBrains stuck in 2011?) test runner what order to run tests in, and now I am slowly working my way through the offending tests.

It turns out that the problem was mostly in tests using objects that were mocked in other tests. The answer is that any test file that mocks an object needs an `@AfterTest` function which applies `unmockkObject()` to each mocked object. I'm going to blame this on having to use JUnit4. I never have had this problem with MockK tests under JUnit5.

# Compose Desktop
(Was: **~Manipulate data in front end and send to back end~**)

This epic will involve splitting out a common part of the `Luminaire` class and using it in both the JVM and JS projects.
Theoretically, serialization will make the sharing of data easy.

The kotlin multiplatform architecture was chosen for this project to leverage the code sharing it promises.
I am leery of the amount of extra effort it will take to build the front end with a non-standard (less mature?) language,
but I am hopeful that there will be an overall benefit.

## 2022-02-13

I've now discovered Compose Desktop, which looks like a much better fit for this project.
This means I'm discarding the whole idea of front-end/back-end.
I only need to have the one executable, so no need for serializing and sending data.

I spent a lot of time fighting with JVM configurations to make the app and tests both run, but that might have had more to do with Big Sur screwing up Java on MacOS.

# Wall

I wrote the (beginning of the) above intro for my next epic, then got stuck trying to choose the technology for the web part. I'm waiting on access to the kotlin slack so that I can hopefully pick the brains of people who can show me the way. I had expected to lay all the groundwork, then build back end and front end for each class of object together, but that doesn't seem to be happening.

`Wall` will be the second type of TheaterPlot object, so this is where common functionality is lifted off of `Luminaire` and made more general.

## 2022-02-01
I'm now drawing `Wall`s. 
Pulled in enough code from the old project to create and write an SVG file.
Write is triggered by hitting an endpoint.

Since there are now two DOMs floating around, renamed all the elements to xmlElement or svgElement, depending.
`CreateWithElement` turned into `CreateWithXmlElement` and `Element` turned into `XmlElement`.

## 2022-01-30
Added parsing of attributes to `Wall`. Built out more in Elemental to support that.

## 2022-01-29
Added `Wall`. Lifted factory code from `Luminaire` into `CreateWithElement` and used it for both `Luminaire` and `Wall`.
`Luminaire` and `Wall` now both inherit from `Elemental`, so that they have a common type. 

# Write modified XML DOM to file

Original file is preserved in a backup directory.

## 2022-01-26
Write the DOM back to the XML file. The `Read` class is now `Xml`, with both reading and writing implemented in its companion object.
Changing Luminaire`'s `address` attribute triggers the write.
(That is the only field that is currently able to be modified.)

## 2022-01-24
Change the value of an attribute.

## 2022-01-23

I need to modify some data, but what is currently available is the `type` attribute for `Luminaire`, which I don't want to be arbitrarily 
changing, as it needs to match up with the luminaire definitions.
This seems like the time to start parsing more `Luminaire` attributes.
I don't need the whole set, but `address` would be a useful thing to be able to easily edit.

## 2022-01-22

This increment took forever. I might have tried to do too much at once. I'm not sure quite how I would have broken it down further.
Perhaps a simpler backup scheme and/or not allowing it to be configurable.

In any event, there are configurations to keep track of:
* a general data directory
    * environment variable: `THEATER_PLOT_DIRECTORY`
    * defaults to `TheaterPlot` within the users home directory
* the backup directory
    * set to `backup` within the general data directory
* the filename of the source XML file
    * environment variable: `THEATER_PLOT_FILENAME`
    * defaults to `plotfile.xml`
    * this is currently expected to be inside the general data directory

When a plotfile is about to be modified, there is a mechanism to back it up.

# Parsing XML
## 2022-01-15

There is now a `Luminaire` class, which reads and requires a `type` attribute, and sets an error state if that is not provided. Much of the infrastructure that is built into `Luminaire` will presumably be extracted into abstract classes when I need them to be shared by another Plot object class. Moved the `Startup` class out of the main server application file to have its own file and tests.

## 2022-10-15

Any class whose instances should be created for / associated with DOM elements will need to register a callback to handle that.
For each element in the DOM, the appropriate callback is invoked.

Simple enough, but the test for it failed... intermittently, and only when run as part of the whole suite of tests. It turned out that the mocks in `ReadTest` were not being cleared, so when `TagRegistryTest` followed `ReadTest` in the test order, it was being run against the mock, which of course did not have the functionality in it. Solution was to apply the `@ExtendWith(MockKExtension::class)` annotation to `ReadTest`, which clears the mocks after each test.

## 2022-01-13

Now registering each element in the DOM.

## 2022-01-13

I need to read in XML and associate elements with objects, but for now I'll settle for seeing that I can read the file. I'm using `Read`'s use of the nascent `TagRegistry` as the hook to test that I can read an XML file. `Read` calls it for the root element in the DOM.

# Startup
## 2022-01-10

I want to keep track of my thought process as I work through my _Theater_ project. I'm writing this first page after the fact, but hopefully I haven't lost track of too many details.

This project is a full-stack application, written in Kotlin. Ideally, each commit will be something very specific and focused. I hope to have something interesting to say about most commits.

Why Kotlin? I'm using it at work as just a JVM language and I've become fascinated by its promise of interoperability. We'll see eventually if there is as much advantage to it as it seems.

Why is this a full-stack app? I poked at writing a MacOS-native app, but I would have to learn a whole new set of libraries. Doing that in Kotlin rather than Objective-C would be an additional PITA. I think I just don't have the time to learn that much. As a full-stack project, anything I learn in the doing of it will be applicable to my paid work (and vice versa).
