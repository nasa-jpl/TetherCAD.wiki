This page provides more information on the design of specific parts of the TetherCAD system, such as how the geometry of the tethers are defined, specifics about the database system, and additional explanation for portions of the system that need it. It is best to read the rest of the documentation first before this portion. 

As stated in the [home page](https://github.jpl.nasa.gov/Tethers/Analysis/wiki/), TetherCAD is a set of python tools to aid in the high-level design of electromechanical tethers. As a result many of its calculations are reasonable approximations rather than very in-depth analyses. 

# Geometry Design

The geometry system is the basis for the operation of the tools, as it provides a way to represent tether designs. These designs are made up of a number of `Layer` objects organized into a tree structure to represent the entire tether. Layers keep track of the layer(s) they contain (if any) to essentially build the tether from the center out, which is one method of how these tethers are constructed. 

## Layers

If you have not already, please familiarize yourself with the [Layer](https://github.jpl.nasa.gov/Tethers/Analysis/wiki/Geometry-Usage#layer-class) class.

The `Layer` object represents a circular layer of material in a tether design. This object can contain layers by wrapping around another "innerLayer", or it can contain other "member" layers which are distributed radially. A layer can have multiple members, but only one innerLayer. For simplicity, each layer only keeps track of the members/inner layer it contains. 

`Layer` provides access to three different dimensions. The first is thickness, which the user must specify in the constructor. The second/third are the inner/outer radius of the layer, which are defined using the thickness and the outer radius of the innerLayer if set. 

### Inner Layer

One of the ways in which layers can encapsulate each other is by wrapping around them. This is represented as a layer's inner layer. Layers do not necessarily need an inner layer, it can simply be a piece of material that wraps nothing. This is how the inner most layer in any tether design or any member is configured, and the lack of an inner layer is used to stop recursive traversals of the tree. 

### Members

The other way in which layers can encapsulate each other is by embedding them, such as wires embedded in a filler material. This possibility is provided by members, which are organized radially within a layer. Members are kept track using a list kept by the Layer object which encapsulates them. There are many different ways to organize these members, and the approach taken here is detailed in the geometry definition section. 

### Geometry Definition

When layers are first created, their constructor defines the geometry of the layer. This includes properly sizing it to fit any members, organizing the members within the layer, and solving any collisions. 

#### Scaling the Start Radius
This process first starts by determining a logical radius, referred to as the member start radius, that allow the members to fit radially within this layer. At a high level: it checks whether the members fit by iteratively placing them, summing the angle taken by each. If this angle sum does not exceed $2\pi$, then the members fit at this radius. Otherwise, the start radius is increased by a configurable step size, and the process starts again.

The fit check for the given list of members is done by iteratively increasing the angle 

The following figure illustrates this process in detail. Theta 0-4 are calculated by defining each triangle between tangent members and the center, and solving. Theta 5 and 6 are done considering each 

![Screenshot 2024-01-18 at 7 00 00 PM](https://github.jpl.nasa.gov/storage/user/10303/files/13982ca2-2789-41e9-875c-870f662de5bb)

TODO: When does this happen, how does it work

### Layer Access & Copies

TODO: why layers are copied, and how to access them

## Wire

Talk about them as a special designation of Layer, representing a wire construction

## RoundTetherDesign

TODO: Layers represent cross section, this object provides helper functions and additional context 










It should contain the following: 

Geometry System:

- Link to concept of layers & members
- Layers contain what they wrap or embedded members. 
- Tethers constructed like an onion from middle->out
- Tether design represented as a linked tree 

- Overview of how geometry definition works (each of the functions in the form of pseudo code) 

- Talk about why this approach was chosen, but some of the limitations too

Database System:

- Link to database overview
- Overall philosophy behind the database: allowing materials and providing traceability for where the numbers come from
- Different databases (wires & materials)
- Representative materials justification
- How unit conversions work (standalone & to convert units to known)

Analyses:

Overall idea of analyses (functions that take design as an input, calculate metrics. Done in a way to allow them to be chained for more powerful applications

Talk about the design behind analyses that are glossed over
- Strength Analyses
- Power Analyses
 - Stability of solutions
- Spooling Analyses
- AC Resistance


