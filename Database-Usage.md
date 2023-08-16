# Overview

This page gives an overview of the database system within TetherCAD. The database system was created to allow the user to use material properties and vendor-wires in their designs. It loads, processes, and provides databases specified in .csv files for use by the system. 

# Types of Databases

There are two types of databases built into the system. The first is a material database. This database stores material properties to be used when constructing layers and by the various analyses. The second is a wire database. This database contains information on wires from vendors that can be used in designs, and either contains electrical or fiber optic wires. It records the following list of material properties from each material:

* Density
* Ultimate Tensile Strength
* Elastic Modulus
* Min and Max Operating Temperatures
* Dielectric Strength
* Dielectric Constant
* Resistivity
* Relative Permeability

Because many different sources may use a number of different units, the units for each of these materials are also recorded along with their value. During processing, the system converts the given unit into a default unit for every entry in the database. 

In addition to these material properties, the name, a material category, notes, and a link to the source are also provided for each material to allow traceability. A predefined set of materials have been added that are common in tether designs, mostly using averages for materials provided by [MatWeb](https://www.matweb.com/).


## Material Database



### Getting Material Properties

## Wire Databases

### Getting Wire Entries

# Adding Wire Databases

# Using Databases at different paths

# Conversion Overview