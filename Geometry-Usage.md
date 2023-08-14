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

## Using each Class:

### Layer Class

The layer class represents the fundamental building block of these tether designs, and are used the most within the design of a tether. Layers encapsulate other layers both concentrically (wrapping around them) and radially (containing members such as wrapped wires, fiber optics, etc.) 

#### Basic Use

A layer has five basic arguments:
* material: The name of the material to use from the material database
* name: A name for the layer. Does not have to be unique, but is very helpful for identifying the layer
* thickness: The thickness of the layer in millimeters. 
* innerLayer: The layer object which this one encapsulates. It is set to none as a default. A layer doesn't _need_ to encapsulate another if it is the bottom most layer.
* memberList: A list of layer objects that should be arranged radially within this layer. It is set to none as a default. 

This code for example, specifies a layer made of FEP, named "WireFill", of thickness 2mm, encapsulating a layer named core, and containing a list of wires:

`layer = Layer("fep", "WireFill", 2, innerLayer=core, memberList=wireList)`

**Note:** In order to prevent a number of errors, any objects that are passed as an inner layer or as part of a list are _deep copied_. This is to ensure that errors do not occur when defining the geometry of layers, and removes the burden from the user to do so. 

#### Visualizing Layers

Once constructed, a set of layers can be visualized using two methods. First, the layer can be visually represented using its illustrate() method. This method traverses the tree and draws all layers at the passed layer and below 

Second, the specific details of a layer can be visualized using the layerDetails() method. This prints the dimensions and other information about the layer, as well as all layers it encapsulates if the recursive argument is set to true. 


### Wire Class

The Wire class is a special designation for the Layer class that allows representations of electrical wires and fiber optic cables to be found. Each Wire, like Layer, is given a material, name, thickness, and innerLayer, but other layers cannot be arranged radially within the Wire class. Additionally, the Wire class requires that its type is set to identify it as "electrical" or "optical" for use by other methods. 

This code defines an electrical wire object, with an insulating material of FEP, encapsulating a copper layer acting as the conductor:

```
conductor = Layer("copper", "Conductor", 0.25)
insulator = Wire("electrical", "fep", "FEP Insulated Wire", 0.15, innerLayer=conductor)
```

A wire can also be set from an entry from a wire database. Grabbing entries from a wire database will be demonstrated in the database section, however once a wire entry has been selected, the 

