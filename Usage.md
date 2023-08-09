# Overview

This section provides a more in-depth usage for TetherCAD. It is split up into three main sections:

* Geometry
* Databases
* Analyses

# Geometry

This section describes more detailed usage for TetherCADs geometry system. This system was created as a way for users to properly describe the construction of their tethers. These tethers are often manufactured by layering/wrapping materials from the inside out, and as a result the construction follows this methodology. 

There are three main classes used within the geometry definition of a tether, each with its own intended purpose:
* **Layer**: A class that represents a layer of material, the fundamental building block of a geometry design
* **Wire**: A special designation of layer used to identify structures used to carry power/data
* **RoundTetherDesign**: A class that provides context/helper functions to a given geometry definition built of Layer(s) and Wire(s)

These fundamentals classes represent the basic structures necessary to define a tether design, and are built so that they can be extended in the future to allow more complex designs/concepts. 

## Layer Class

The layer class represents the fundamental building block of these tether designs, and are used the most within the design of a tether. Layers encapsulate other layers both concentrically (wrapping around them) and radially (containing members such as wrapped wires, fiber optics, etc.) 

A layer has five basic arguments:
* material: The name of the material to use from the material database
* name: A name for the layer. Does not have to be unique, but is very helpful for identifying the layer
* thickness: The thickness of the layer in millimeters. 
* innerLayer: The layer object which this one encapsulates. It is set to none as a default. A layer doesn't _need_ to encapsulate another if it is the bottom most layer.
* memberList: A list of layer objects that should be arranged radially within this layer. It is set to none as a default. 

This code for example, specifies a layer made of FEP, of thickness 2mm, encapsulating a core layer, and containing a list of wires:

`layer = Layer("fep", "layer", 2, innerLayer=core, memberList=wireList)`