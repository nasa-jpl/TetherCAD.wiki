# Overview

This page gives an overview of the database system within TetherCAD. The database system was created to allow the user to use material properties and vendor-wires in their designs. It loads, processes, and provides databases specified in .csv files for use by the system. 

## Material Database

There are two types of databases built into the system. The first is a material database. This database stores material properties to be used when constructing layers and by the various analyses. The second is a wire database. This database contains information on wires from vendors that can be used in designs, and either contains electrical or fiber optic wires. It records the following list of material properties from each material:

* Density
* Ultimate Tensile Strength
* Yield Stress
* Elastic Modulus
* Min and Max Operating Temperatures
* Dielectric Strength
* Dielectric Constant
* Resistivity
* Relative Permeability

In addition to these material properties, the name, a material category, notes, and a link to the source are also provided for each material to allow traceability. A predefined set of materials have been added that are common in tether designs, mostly using averages for materials provided by [MatWeb](https://www.matweb.com/).

Because many different sources may use a number of different units, the units for each of these materials are also recorded along with their value. During processing, the system converts the given unit into a default unit for every entry in the database. In the event a material is missing an entry that is necessary, a value is pulled from a _representative material entry_. These are entries, corresponding to the material category that gives material properties averaged over a number of materials of the material type. There are five representative materials within the system:
* Polymer
* Metal
* Ferromagnetic Metal (just called ferromagnetic)
* Aramid
* Glass

### Adding Materials

Materials can be added by simply modifying the existing .csv file. Simply fill in the fields and rerun the code and the new material will be added to the DataFrame. 

## Wire Databases

The second of the two types of databases built into the system is the Wire database. This database has two subtypes: electrical and optical. Each wire database is designed to correspond to a single catalog portion from a vendor.  

A note from the time of writing: using the provided weight/length and tensile strength fields for electrical and optical wires has not yet been integrated into the system. 

### Electrical Wire Database

The electrical Wire database is used to record vendor-provided specs for electrical wires. It uses a different format that the material database, and provides the following information:
* Part Number
* American Wire Guage (AWG)
* Strands/AWG
* Conductor Material
* Insulation Material
* Insulation Thickness
* Insulation Outer Diameter
* Conductor Outer Diameter
* Weight/length
* Voltage Rating (DC)

The unit for each column is added above the column, and this is used by the system to convert the unit given by the database entry to the specified defaults within the system. 

### Optical Wire Database

Similar to the electrical wire database, the optical wire database is used to record vendor-provided specs for optical fibers. Its format is similar to the electrical wire database, with the unit specified for each column, and provides the following information:
* Part Number
* Type: (singlemode or multimode)
* Core outer diameter
* Cladding outer diameter
* Jacket outer diameter
* Jacket Material
* Weight/Length
* Tensile Strength

### Adding Wire Databases

## Using the DatabaseControl object

This section explains key points about using the DatabaseControl object. 

### Creating a DatabaseControl object 

The DatabaseControl class is a singleton, meaning only one is allowed within the program. Once one has been instantiated, all other constructor calls return the same already constructed object. This allows a single DatabaseControl object to be shared between different modules without relying on passing. 

A DatabaseControl object can be accessed with the following code:

```
import tethercad.databases.DatabaseControl as DB

databases = DB.DatabaseControl()
```

This databases object then provides all of the databases and helper functions to be used in a program.

### Accessing Databases

### Getting Material Properties

Within the DatabaseControl class, a helper function can be used to get

### Getting Wire Entries

# Adding Wire Databases

# Using Databases at different paths

# Conversion Overview