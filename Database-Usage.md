# Overview

This page gives an overview of the database system within TetherCAD. The database system was created to allow the user to use material properties and vendor-wires in their designs. It loads, processes, and provides databases specified in .csv files for use by the system, of which there are two types. The first is a material database. This database stores material properties to be used when constructing layers and by the various analyses. The second are wire databases. These databases contain information on wires from vendors that can be used in designs, and either contains electrical or fiber optic wires.

## Material Database

The material database stores the material properties for many different materials. Layer objects require the name of a material entry to be passed on initialization, which corresponds to an entry within this database. Analyses for various performance metrics of the tether design use the specified material name to access the appropriate material database entry, and then use the values it contains as part of the analysis. 

The material database records the following list of properties for each material:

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

Because many different sources may use a number of different units, the units for each of these materials are also recorded along with their value. During processing, the system converts the given unit into a default unit for every entry in the database. 

In the event a material is missing an entry that is necessary, a value is pulled from a _representative material entry_. These are entries, that are used to fill in the blanks when value are missing. The values for these entries are set by averaging the values of material properties of the same type. For example: the "Metal" representative entry gets its density as an average of the densities of all of the materials within the database. There are five representative materials within the system:
* Polymer
* Metal
* Ferromagnetic Metal (just called ferromagnetic)
* Aramid
* Glass

### Adding Materials

Materials can be added by modifying the existing .csv file. Simply fill in the fields and rerun the code and the new material will be added to the DataFrame. In addition, a completely separate material database can be specified if desired. The DatabaseControl object can be initialized with a path that overrides the default (set to the databases folder within TetherCAD) to use a different database. Any material database _must_ have the name: "material_DB.csv" and should follow the exact same format as the original. 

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

Similar to the electrical wire database, the optical wire database is used to record vendor-provided specs for optical fibers. Its format is similar to the electrical wire database, and provides the following information:
* Part Number
* Type: (singlemode or multimode)
* Core outer diameter
* Cladding outer diameter
* Jacket outer diameter
* Jacket Material
* Weight/Length
* Tensile Strength

Additionally, the values for core/cladding outer diameter do _not_ need to be set for singlemode fiber entries, as they follow a standard and are determined internally by the system. 

The unit for each column is added above the column, and this is used by the system to convert the unit given by the database entry to the specified defaults within the system. 

### Adding Wire Databases

Currently, there are two wire databases within the system. One optical, corresponding to Linden Photonic's RadHard 2023 optical fiber catalog, and Teledyne's 2023 High Voltage FEP wire catalog. Additionally, there are template databases for both Wire and Optical Fiber database formats included in the databases folder within the code for the tool. 

Each Wire or Optical database needs to follow the format specified by the tempates, and may have any name as long as it ends with: "_WireDB.csv" or "_OpticalDB.csv" and does not include any other underscores. The names represent the designator for Wire or Optical fiber databases respectively. 

These .csv files must be included in the search path for the DatabaseControl object (the file's own location by default) to be processed into databases for use. 

## Using the DatabaseControl object

This section explains key points about using the DatabaseControl object. 

### Creating a DatabaseControl object 

The DatabaseControl class is a singleton, meaning only one is allowed within the program. Once one has been instantiated, all other constructor calls return the same already constructed object. This allows a single DatabaseControl object to be shared between different modules without relying on passing. 

A DatabaseControl object can be accessed with the following code:

```
import databases.DatabaseControl as DB

databases = DB.DatabaseControl()
```

This databases object then provides all of the databases and helper functions to be used in a program.

### Accessing Databases

Once loaded into the system, each database is loaded into one of three areas. 

The material database is loaded into the material_db member function, and the wire/optical fiber databases are each loaded into their own dictionary with a key matching the database name (the filename without the _WireDB.csv or _OpticalDB.csv endings). The database is stored as the value in the form of a pandas DataFrame. For example, the Teledyne-HV-FEP-2023 wire database and LindenPhotonics-RadHard-2023 database can be accessed with the following code:

```
import databases.DatabaseControl as DB

databases = DB.DatabaseControl()

foData = databases.optical_db_dict["LindenPhotonics-RadHard-2023"]
wireData = databases.wire_db_dict["Teledyne-HV-FEP-2023"]
```

### Getting Material Properties

Generally, the material database access is done internally by anything that needs it. However a pair of helper functions used by the system allow the user to access materials and their properties:

`get_material_entry("material name")` can be used to return a DataFrame of the entry, and the `get_material_property(materialEntry, "property")` function can be used to cleanly extract a specific value from that entry. 

### Changing the Database location

By default, the `DatabaseControl` object searches its own directory for the material database and any wire databases. However, for ease of use with custom implementations the user can also specify their own directory in which to search. To facilitate this, the `DatabaseControl` object has the `'load_from_folder()` function. This function takes a string containing the path to the folder containing the database files, and reloads the database object from files contained in that folder. Stick this function call at the top of the program to ensure it is reloaded for all analyses:

```
from databases.DatabaseControl import DatabaseControl, searchEntry, build_multiplier
from tether_analysis.TetherDesign import Layer, Wire, RoundTetherDesign

databases = DatabaseControl()

databases.load_from_folder('path/to/your/folder') # Searches for material and wire databases from the specified location
```

### Getting Wire Entries

Once the database has been loaded (using the database dictionary from the DatabaseControl object), entries can be searched using the built in search entry function. This function takes in a database object (DataFrame) and a dictionary of key-value pairs. It finds any entries that have matches to all of the values within the aforementioned dictionary. The keys of the dictionary correspond to the column name, and the value is the value expected from that column.

An example of this process, used to select a wire and optical fiber by their respective part numbers is shown below:

```
from databases.DatabaseControl import DatabaseControl, searchEntry

databases = DatabaseControl()

foData = databases.optical_db_dict["LindenPhotonics-RadHard-2023"]
wireData = databases.wire_db_dict["Teledyne-HV-FEP-2023"]

optQueryDict = {"Part #" : "LINDEN-SPE-7209"}
wireQueryDict = {"Part #" : "178-9560"}

foEntry = searchEntry(foData, optQueryDict)
wireEntry = searchEntry(wireData, wireQueryDict)
```

This function will return a DataFrame composed of any and all entries that have column/value pairs matching what is passed, and may contain more than one entry. 
