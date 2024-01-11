# Overview

This page demonstrates key points of using the analyses within the tools. These analyses fall into several categories:
* [Geometry-Informed Analyses](https://github.jpl.nasa.gov/Tethers/Analysis/wiki/Geometry-Informed-Analyses)
* Electrical Characteristics
* Power Analysis
* Communications Characteristics
* Spooling Estimations

The geometry-informed characteristics are included into the RoundTetherDesign object, since they directly rely on the tether's construction to be calculated. It consists of the mass estimation/breakdown, estimation of yield strength bounds, and rules of thumb used to estimate the tether's minimum bend radius. 

The other analyses take a RoundTetherDesign object and some additional information as an input and informs on the operation of the tether design in terms of its electrical/comms characteristics, power transmission ability, and spooling estimations. 

# Geometry-Informed Characteristics

The geometry informed characteristics encompass the analyses that rely on the tether's construction to be calculate. Each is its own standalone function that can be used to provide more information, but the high-level results can also be viewed using the `RoundTetherDesign.tetherDetails()` function. 

## Mass

The RoundTetherDesign class has a `calculateMass()` function which traverses the tree layer by layer and calculates the mass from the layer's volume and density of its material. This function is run on construction of the RoundTetherDesign object, but can also be run standalone for more information. 

This function has only two, optional, arguments:
* breakdown: Toggles returning a matrix of layer specific mass information for the tether. Defaults to False.
* verbose: Prints the aforementioned matrix in a more human-readable format. Defaults to false. 

An example of calculating the mass information for a given tether design with an abbreviated output (which can get  quite long) is shown below using the same tether design from the Quick Start page:

### Code
```
from tethercad.tether_analysis.TetherDesign import Layer, Wire, RoundTetherDesign

# Construct a kapton insulated copper wire
conductor = Layer("copper", "Conductor", 0.25)
insulator = Wire("electrical", "kapton", "Kapton Wire", 0.15, innerLayer=conductor)

# Arrange the wires in a list
wireList = [insulator, insulator, insulator, insulator]

# Build the layers of the tether
core = Layer("fep", "Core", 0.25, color="black")
memLayer = Layer("fep", "Wires", 0.1, innerLayer=core, memberList=wireList)
strength_layer = Layer("vectran_kuraray_ht", "strength_layer", 0.15, innerLayer=memLayer)
abrasionLayer = Layer("ptfe", "abrasion", 0.2, innerLayer=strength_layer)

# Pass to a tether design object
tether = RoundTetherDesign("Example", abrasionLayer, 100)

# Calculate mass & 
mass = tether.calculateMass(breakdown=False, verbose=True)
```

### Output (Abbreviated)
![Screenshot 2024-01-03 at 5 40 45 PM](https://github.jpl.nasa.gov/storage/user/10303/files/95b360df-a592-4126-992c-0f008b8f8b07)

## Strength

The strength analysis within the tools is split into two different analyses which define estimates for the upper and lower bounds on the tether's strength, expressed in newtons. Both analyses, `unhelixStrength()` and `straightRunStrength()` are run automatically when creating a RoundTetherDesign object and correspond to its `strengthUpperBound` and `strengthLowerBound` members respectively.

### Unhelix Strength

The upper bound estimate is the `RoundTetherDesign.unhelixStrength()` function, which calculates the breaking force from the yield stress/strain assuming helixed layers would see load only after the tether has stretched some amount. Layers only contribute if their length  is less than or equal to the first yield strain reach by the materials. This analysis has two arguments:
* output: Whether to print the analysis results in addition to returning the value. Defaults to True.
* verbose: Whether to include a per-layer breakdown on strength contribution when output is True. Defaults to False. 

An example of the `unhelixStrength` analysis can be seen below using the example tether design from the quick start section:

#### Code

```
from tethercad.tether_analysis.TetherDesign import Layer, Wire, RoundTetherDesign

# Construct a kapton insulated copper wire
conductor = Layer("copper", "Conductor", 0.25)
insulator = Wire("electrical", "kapton", "Kapton Wire", 0.15, innerLayer=conductor)

# Arrange the wires in a list
wireList = [insulator, insulator, insulator, insulator]

# Build the layers of the tether
core = Layer("fep", "Core", 0.25, color="black")
memLayer = Layer("fep", "Wires", 0.1, innerLayer=core, memberList=wireList)
strength_layer = Layer("vectran_kuraray_ht", "strength_layer", 0.15, innerLayer=memLayer)
abrasionLayer = Layer("ptfe", "abrasion", 0.2, innerLayer=strength_layer)

# Pass to a tether design object
tether = RoundTetherDesign("Example", abrasionLayer, 100)

# Calculate unhelix strength
strengthUpperBound = tether.unhelixStrength(output=True, verbose=True)
```

#### Output 
![Screenshot 2024-01-03 at 6 41 20 PM](https://github.jpl.nasa.gov/storage/user/10303/files/686821cc-9a2f-4faa-8cdd-c58adcc629a9)

### Straight Run Strength

The lower bound estimate of a tether's strength is provided by the `RoundTetherDesign.straightRunStrength()` function. This analysis assumes that all layers in a construction see load immediately, without accounting for helixed members. Like the `unhelixStrength()` function this has two optional arguments:
* output: Whether to print the analysis results in addition to returning the value. Defaults to True.
* verbose: Whether to include a per-layer breakdown on strength contribution when output is True. Defaults to False. 

An example of the `straightRunStrength` analysis can be seen below using the example tether design from the quick start section:

#### Code
```
from tethercad.tether_analysis.TetherDesign import Layer, Wire, RoundTetherDesign

# Construct a kapton insulated copper wire
conductor = Layer("copper", "Conductor", 0.25)
insulator = Wire("electrical", "kapton", "Kapton Wire", 0.15, innerLayer=conductor)

# Arrange the wires in a list
wireList = [insulator, insulator, insulator, insulator]

# Build the layers of the tether
core = Layer("fep", "Core", 0.25, color="black")
memLayer = Layer("fep", "Wires", 0.1, innerLayer=core, memberList=wireList)
strength_layer = Layer("vectran_kuraray_ht", "strength_layer", 0.15, innerLayer=memLayer)
abrasionLayer = Layer("ptfe", "abrasion", 0.2, innerLayer=strength_layer)

# Pass to a tether design object
tether = RoundTetherDesign("Example", abrasionLayer, 100)

# Calculate straight-run strength
strengthLowerBound = tether.straightRunStrength(output=True, verbose=True)
```

#### Output (abbreviated)
![Screenshot 2024-01-04 at 4 20 06 PM](https://github.jpl.nasa.gov/storage/user/10303/files/6f6c442e-26b5-414b-bfc5-6bf83129d745)

## Minimum Bend Radius

The `RoundTetherDesign` class has a function called `calculateMinBendRadius()` which estimates the minimum bending radius for a given tether design based on rules of thumb from vendors and the fiber optic association. There are three guidelines used within TetherCAD:
* The MBR should be no smaller than 8 times the overall tether diameter. 
* The MBR should be no smaller than 12 times the diameter of the largest electrical wire.
* The MBR should be no smaller than 20 times the diameter of the largest fiber optic wire. 

These guidelines are adapted from the following sources:
[Fiber Optic Association](https://www.thefoa.org/tech/ref/install/bend_radius.html#:~:text=The%20normal%20recommendation%20for%20fiber,10%20times%20the%20cable%20diameter)
[CMA Cable (NO LONGER EXISTS, FIND NEW SOURCE!)](https://www.cmacable.com/wp-content/uploads/2019/03/190328-calc-min-bend-radius-conductive-cables.pdf)

The `calculateMinBendRadius()` function calculates each of these guidelines and returns the greatest as the minimum bend radius of the tether. This information is calculated on the creation of a `RoundTetherDesign` object and is printed with the `tetherDetails()` function, but can also be run standalone:

### Code
```
from tethercad.tether_analysis.TetherDesign import Layer, Wire, RoundTetherDesign

# Construct a kapton insulated copper wire
conductor = Layer("copper", "Conductor", 0.25)
insulator = Wire("electrical", "kapton", "Kapton Wire", 0.15, innerLayer=conductor)

# Arrange the wires in a list
wireList = [insulator, insulator, insulator, insulator]

# Build the layers of the tether
core = Layer("fep", "Core", 0.25, color="black")
memLayer = Layer("fep", "Wires", 0.1, innerLayer=core, memberList=wireList)
strength_layer = Layer("vectran_kuraray_ht", "strength_layer", 0.15, innerLayer=memLayer)
abrasionLayer = Layer("ptfe", "abrasion", 0.2, innerLayer=strength_layer)

# Pass to a tether design object
tether = RoundTetherDesign("Example", abrasionLayer, 100)

# Calculate minimum bend radius 
minBend = tether.calculateMinBendRadius()
print("Min Bend Radius: %f mm" % minBend)
```

### Output
![Screenshot 2024-01-05 at 5 08 12 PM](https://github.jpl.nasa.gov/storage/user/10303/files/9c9a5ab8-c196-4aae-8667-18a34c4c6a8c)



# Electrical Characteristics

The electrical characteristic analyses are a set of sub analyses (used by the power transmission analyses) that inform on the electrical characteristics of electrical `Wire`s contained within a tether design. They consist of the following two functions:
* `calculate_wire_resistance()`: Calculates the resistance of a single wire, adjusting for temperature
* `calculate_equivalent_resistance()`: Calculates the equivalent resistance of parallel wires in a passed list


## Single Wire Resistance

This analysis calculates the resistance from the resistivity of the conductor material at 20 degrees celsius, and then uses the temperature to calculate a coefficient used to adjust the resistance for the desired temperature, which is returned. This analysis takes the following arguments:
* wire: A Wire object (electrical) to calculate the resistance of.
* temp: The temperature of the wire in celsius.

An example of calculating the resistance for one of the wires in a tether design is given below:

### Code
```
from tethercad.tether_analysis.TetherDesign import Layer, Wire, RoundTetherDesign
from tethercad.calculation_libraries.PowerAnalysis import calculate_wire_resistance

# Construct a kapton insulated copper wire
conductor = Layer("copper", "Conductor", 0.25)
insulator = Wire("electrical", "kapton", "Kapton Wire", 0.15, innerLayer=conductor)

# Arrange the wires in a list
wireList = [insulator, insulator, insulator, insulator]

# Build the layers of the tether
core = Layer("fep", "Core", 0.25, color="black")
memLayer = Layer("fep", "Wires", 0.1, innerLayer=core, memberList=wireList)
strength_layer = Layer("vectran_kuraray_ht", "strength_layer", 0.15, innerLayer=memLayer)
abrasionLayer = Layer("ptfe", "abrasion", 0.2, innerLayer=strength_layer)

# Pass to a tether design object
tether = RoundTetherDesign("Example", abrasionLayer, 100)

# Calculate single wire resistance
singleWireResistance = calculate_wire_resistance(tether.getLayerAtPath("L3M1L1"), 30)
print("Resistance: %f ohms" % singleWireResistance)
```

### Output
![Screenshot 2024-01-04 at 5 11 41 PM](https://github.jpl.nasa.gov/storage/user/10303/files/f9f8931e-fae9-41fd-ac67-a20c23ca0094)

## Equivalent Resistance

This analysis makes use of the single wire resistance function to calculate the effective parallel resistance of wires objects passed in a list, assuming each is the same temperature. It takes two arguments:
* wireList: The list of Wire objects (electrical) for which to calculate the equivalent resistance.
* temp: The temperature of the wires in celsius.

An example of calculating the equivalent resistance for two wires is given below:

### Code
```
from tethercad.tether_analysis.TetherDesign import Layer, Wire, RoundTetherDesign
from tethercad.calculation_libraries.PowerAnalysis import calculate_equivalent_resistance

# Construct a kapton insulated copper wire
conductor = Layer("copper", "Conductor", 0.25)
insulator = Wire("electrical", "kapton", "Kapton Wire", 0.15, innerLayer=conductor)

# Arrange the wires in a list
wireList = [insulator, insulator, insulator, insulator]

# Build the layers of the tether
core = Layer("fep", "Core", 0.25, color="black")
memLayer = Layer("fep", "Wires", 0.1, innerLayer=core, memberList=wireList)
strength_layer = Layer("vectran_kuraray_ht", "strength_layer", 0.15, innerLayer=memLayer)
abrasionLayer = Layer("ptfe", "abrasion", 0.2, innerLayer=strength_layer)

# Pass to a tether design object
tether = RoundTetherDesign("Example", abrasionLayer, 100)

# List of wires to use
wireList = [tether.getLayerAtPath("L3M1L1"), tether.getLayerAtPath("L3M3L1")]

# Calculate equivalent resistance
equivalentResistance = calculate_equivalent_resistance(wireList, 30)
print("Resistance: %f ohms" % equivalentResistance)
```

### Output
![Screenshot 2024-01-04 at 5 18 45 PM](https://github.jpl.nasa.gov/storage/user/10303/files/eea4c039-fa08-4007-befc-c693f12469e6)

# Power Analyses

Currently, the power analysis only consists of a DC power analysis. Given a tether design, source voltage, desired power transmission, and a list of send/return paths, this analysis calculates the efficiency of the tether to deliver the desired power.

It requires the user to identify the send and return wires for the tether, by passing the layer paths of the desired wires in a pair of lists. The paths of available wires within a design can be found using the RoundTetherDesign.findWires() function. 

The analysis attempts to find a solution by formulating a quadratic equation using the total equivalent resistance of the tether, input voltage, desired output power as coefficients for a variable representing current: $R_{eq}i^2 - V_{in}i + P_{out} = 0$. An off the shelf solver is used to find the roots of this equation, and any real results represents a valid input current. Generally, two solutions will be returned. The first is a more stable solution, as increasing the current further results in a positive change, which is more efficient. The second is a less stable solution, as increasing the current further results in a negative change, and is much less efficient. 

The analysis returns the efficiency expressed as a percentage for each solution of the tether design's power transmission. Additionally, the analysis prints more specific information when the print results argument it set to true, and per-conductor information when the verbose flag is set to true. 

## DC Power Transmission Example

Here is an example of defining a 100m tether using vendor data, and then running the DC power transmission analysis.

### Code
```
from tethercad.databases.DatabaseControl import DatabaseControl, searchEntry, build_multiplier
from tethercad.tether_analysis.TetherDesign import Layer, Wire, RoundTetherDesign
from tethercad.calculation_libraries.PowerAnalysis import dc_power_transmission_analysis

databases = DatabaseControl()

### Build wire from database ###
wireData = databases.wire_db_dict["Teledyne-HV-FEP-2023"]
wireQueryDict = {"Part #" : "178-9560"}
wireEntry = searchEntry(wireData, wireQueryDict)
wire = Wire.from_entry("electrical", wireEntry)

### Determine dimensions of fiber optics ###
core_od = 9 * build_multiplier("micron", "mm")
cladding_od = 125 * build_multiplier("micron", "mm")
jacket_od = 1.7

### Calculate thicknesses ###
core_thickness = core_od / 2
clad_thickness = (cladding_od - core_od) / 2
jacket_thickness = (jacket_od - cladding_od) / 2

### Override fiber optic object with a custom one that matches the measured size ###
core = Layer("silica", "silica_core", core_thickness)
cladding = Layer("silica", "silica_cladding", clad_thickness, innerLayer=core)
fo = Wire("optical", "lcp", "Linden SPE-7209", jacket_thickness, innerLayer=cladding)

### Build arrangement of radial members ###
wireList = [wire, fo, wire, wire, fo, wire]

### Build Layer Tree ###
core = Layer("fep", "FEP Core", 0.5)
memLayer = Layer("fep", "Members", 1, innerLayer=core, memberList=wireList, helixAngle=65)
strength = Layer("vectran_kuraray_ht", "strength", 0.3, innerLayer=memLayer)
abrasion = Layer("fep", "abrasion", 0.25, innerLayer=strength, color="olivedrab")

### Create tether design using the layer tree, and set the length to 100m ###
hundred_m_tether = RoundTetherDesign("Example Tether 100m", abrasion, 100)

### Grab all wires in the design and specify send/return paths ###
powerWireList = hundred_m_tether.findWires("electrical")
send_names = [powerWireList[0], powerWireList[2]]
return_names = [powerWireList[1], powerWireList[3]]

### Run the DC Power Analysis ###
efficiency = dc_power_transmission_analysis(hundred_m_tether, 240, 1000, send_names, return_names, True)

### Draw Tether ###
hundred_m_tether.illustrate(figdim=5)
```

### Output
<img width="374" alt="Screenshot 2023-12-29 at 4 07 20 PM" src="https://github.jpl.nasa.gov/storage/user/10303/files/983ef80b-e080-44ac-acd9-4871c7e37a28">

![Screenshot 2023-08-22 at 7 41 00 PM](https://github.jpl.nasa.gov/storage/user/10303/files/bfcb15ed-a0ce-44d6-8ff2-0e4ead97fce1)

# Communication Characteristics

In addition to electrical characteristics, a number of functions exist to provide useful information for communication/frequency dependent behavior of the tether design. These are the beginning portion of a larger effort to provide analyses informing on AC power transmission and data rate estimates for wires in a given tether design, however these analyses are not yet complete or verified and are not included as a result. 

## RLCG Transmission Line Model
An RLCG transmission line is used to model the tether for future use in communications/AC power analyses. In order to simplify this model however, the following assumptions are made:
* Wires used are identical, mixing of different wire sizes/materials is not allowed. This is to keep the estimation of the system simple. 
* It is assumed that the dielectric/magnetic characteristics of material between two wires matches the insulation material of the two wires. 
* For communications, only a pair of wires may be used, other wires are not considered as part of the model.

A depiction of this model can be seen in the following figure (Credit Mathworks, https://www.mathworks.com/help/simrf/ref/rlcgtransmissionline.html):

![image](https://github.jpl.nasa.gov/storage/user/10303/files/fb6b6e6f-089c-44e2-aaed-ad9230bf6a28 "RLCG Model Depiction")


The resistive portion of the RLCG model is frequency dependent, using an AC resistance analysis specified in "_Practical continuous functions for the internal impedance of solid cylindrical conductors_", by David W. Knight, specifically the RAC - TED - ML approach from page 31. It also uses equations from "_Transmission Lines and Lumped Circuits_" by Giovanni Miano and Antonio Maffucci.

The inductance, capacitance, and conductance portions are asymptotic and calculated using equations from "_Analysis of Multiconductor Transmission Lines_" by Clayton R. Paul. The specific pages/equations used are specified by comments at each function in `CommAnalysis.py`.

There are five analyses currently provided by `CommAnalysis.py`: one AC resistance calculation and the calculations of the four parameters as part of the RLCG model. 

## AC Resistance

The AC resistance analysis uses the RAD - TED - MC approach previously mentioned to estimate the resistance of a wire path due to the skin effect at a given frequency. It calculates the AC resistance factor, $\Xi = R_{ac} / R_{dc}$, which is used along with the DC resistance of the wire to find the AC resistance. Equations used to calculate $\Xi$ can be found on page 31 of "_Practical continuous functions for the internal impedance of solid cylindrical conductors_".

The AC resistance calculation takes in four arguments:
* Send wire: the wire object (electrical) used as a send path.
* Return wire: the wire object (electrical) used as a return path.
* Frequency: the frequency of the frequency of the signal in Hz. 
* Temperature: the temperature of the wires in celsius. 

An example calculating the AC resistance for a send/return path and its output are shown below:

### Code
```
from tethercad.tether_analysis.TetherDesign import Layer, Wire, RoundTetherDesign
from tethercad.calculation_libraries.CommAnalysis import ac_resistance

# Construct a kapton insulated copper wire
conductor = Layer("copper", "Conductor", 0.25)
insulator = Wire("electrical", "kapton", "Kapton Wire", 0.15, innerLayer=conductor)

# Arrange the wires in a list
wireList = [insulator, insulator, insulator, insulator]

# Build the layers of the tether
core = Layer("fep", "Core", 0.25, color="black")
memLayer = Layer("fep", "Wires", 0.1, innerLayer=core, memberList=wireList)
strength_layer = Layer("vectran_kuraray_ht", "strength_layer", 0.15, innerLayer=memLayer)
abrasionLayer = Layer("ptfe", "abrasion", 0.2, innerLayer=strength_layer)

# Pass to a tether design object
tether = RoundTetherDesign("Example", abrasionLayer, 100)

# List of wires to use
wireList = [tether.getLayerAtPath("L3M1L1"), tether.getLayerAtPath("L3M3L1")]

# Calculate AC resistance at 1kHz
acResistance = ac_resistance(wireList[0], wireList[1], 1e6, 30)
print("Resistance: %f ohms" % acResistance)
```

### Output
![Screenshot 2024-01-05 at 4 55 05 PM](https://github.jpl.nasa.gov/storage/user/10303/files/41823476-5988-4702-a212-6dad74c2846a)

## Resistance Parameter

The resistance parameter analysis uses the AC resistance analysis and combines it with equations for the impedance and surface inductance to calculate the per-unit-length impedance of a tether design in Ohm/m. Equations 5.42 and 5.44 for the surface inductance and surface impedance can be found on pages 196 and 197 of "_Transmission Lines and Lumped Circuits_" by Giovanni Miano and Antonio Maffucci. The function `resistance_parameter()` can be found in `CommAnalysis.py` and takes the following arguments:
* send_wire: A Wire object (electrical) within a tether design to act as the send path.
* return_wire: A Wire object (electrical) within a tether design to act as the return path.
* frequency: The frequency of the signal in Hz.
* temperature: The temperature of the wires in celsius. 

An example calculating the per-unit-length impedance for a tether design is shown below:

### Code
```
from tethercad.tether_analysis.TetherDesign import Layer, Wire, RoundTetherDesign
from tethercad.calculation_libraries.CommAnalysis import resistance_parameter

# Construct a kapton insulated copper wire
conductor = Layer("copper", "Conductor", 0.25)
insulator = Wire("electrical", "kapton", "Kapton Wire", 0.15, innerLayer=conductor)

# Arrange the wires in a list
wireList = [insulator, insulator, insulator, insulator]

# Build the layers of the tether
core = Layer("fep", "Core", 0.25, color="black")
memLayer = Layer("fep", "Wires", 0.1, innerLayer=core, memberList=wireList)
strength_layer = Layer("vectran_kuraray_ht", "strength_layer", 0.15, innerLayer=memLayer)
abrasionLayer = Layer("ptfe", "abrasion", 0.2, innerLayer=strength_layer)

# Pass to a tether design object
tether = RoundTetherDesign("Example", abrasionLayer, 100)

# List of wires to use
wireList = [tether.getLayerAtPath("L3M1L1"), tether.getLayerAtPath("L3M3L1")]

# Calculate unit length impedance 
imped = resistance_parameter(wireList[0], wireList[1], 1e3, 30)
print("Impedance: {} ohm/m".format(imped))
```

### Output
![Screenshot 2024-01-08 at 6 26 27 PM](https://github.jpl.nasa.gov/storage/user/10303/files/86ba3b77-f641-4ffe-8ce8-99783daae0e2)


## Inductance Parameter

The inductance parameter analysis uses an equation for the asymptote of the inter-wire inductance with respect to frequency. This representation acts as an estimate of the per-unit-length inductance between the two specified wires, giving its result H/m. Equation 4.41 in "_Analysis of Multiconductor Transmission Lines_", by Clayton R. Paul. 

It can be accessed using the function `indutance_parameter()` from `CommAnalysis.py`, takes the following arguments: 
* send_wire: A Wire object (electrical) for the send path.
* return_wire: A Wire object (electrical) for the return path.

An example showing how to calculate this function using an example tether design can be seen below:

### Code
```
from tethercad.tether_analysis.TetherDesign import Layer, Wire, RoundTetherDesign
from tethercad.calculation_libraries.CommAnalysis import inductance_parameter

# Construct a kapton insulated copper wire
conductor = Layer("copper", "Conductor", 0.25)
insulator = Wire("electrical", "kapton", "Kapton Wire", 0.15, innerLayer=conductor)

# Arrange the wires in a list
wireList = [insulator, insulator, insulator, insulator]

# Build the layers of the tether
core = Layer("fep", "Core", 0.25, color="black")
memLayer = Layer("fep", "Wires", 0.1, innerLayer=core, memberList=wireList)
strength_layer = Layer("vectran_kuraray_ht", "strength_layer", 0.15, innerLayer=memLayer)
abrasionLayer = Layer("ptfe", "abrasion", 0.2, innerLayer=strength_layer)

# Pass to a tether design object
tether = RoundTetherDesign("Example", abrasionLayer, 100)

# List of wires to use
wireList = [tether.getLayerAtPath("L3M1L1"), tether.getLayerAtPath("L3M3L1")]

# Calculate unit length impedance 
inductance = inductance_parameter(wireList[0], wireList[1])
print("Inductance: {} H/m".format(inductance))
```

### Output
![Screenshot 2024-01-09 at 6 38 29 PM](https://github.jpl.nasa.gov/storage/user/10303/files/2180f724-9047-427c-a9b1-34bc0a3edb0e)

## Capacitance Parameter

Like the inductance parameter, the capacitance parameter approximates the per unit length capacitance without considering the frequency of the signal. This is calculated using equation 4.38 in "_Analysis of Multiconductor Transmission Lines_", by Clayton R. Paul. The assumption is made that the material separating the two wires are homogeneous, having the same material properties of both wire's insulation material. The result has a unit of F/m.  

The analysis can be run by calling `capacitance_parameter()` found in `CommAnalysis.py`, and has the following arguments:
* send_wire: A Wire object (electrical) for the send path.
* return_wire: A Wire object (electrical) for the return path.

An example of calculating the per-unit-length capacitance and its output is shown below:

### Code
```
from tethercad.tether_analysis.TetherDesign import Layer, Wire, RoundTetherDesign
from tethercad.calculation_libraries.CommAnalysis import capacitance_parameter

# Construct a kapton insulated copper wire
conductor = Layer("copper", "Conductor", 0.25)
insulator = Wire("electrical", "kapton", "Kapton Wire", 0.15, innerLayer=conductor)

# Arrange the wires in a list
wireList = [insulator, insulator, insulator, insulator]

# Build the layers of the tether
core = Layer("fep", "Core", 0.25, color="black")
memLayer = Layer("fep", "Wires", 0.1, innerLayer=core, memberList=wireList)
strength_layer = Layer("vectran_kuraray_ht", "strength_layer", 0.15, innerLayer=memLayer)
abrasionLayer = Layer("ptfe", "abrasion", 0.2, innerLayer=strength_layer)

# Pass to a tether design object
tether = RoundTetherDesign("Example", abrasionLayer, 100)

# List of wires to use
wireList = [tether.getLayerAtPath("L3M1L1"), tether.getLayerAtPath("L3M3L1")]

# Calculate unit length impedance 
capacitance = capacitance_parameter(wireList[0], wireList[1])
print("Capacitance: {} F/m".format(capacitance))
```

### Output
![Screenshot 2024-01-09 at 7 13 53 PM](https://github.jpl.nasa.gov/storage/user/10303/files/1a157876-032e-4b0e-a87d-b868f9603959)


## Conductance Parameter

Like the capacitance and inductance parameters, the inter-wire conductance is estimated independent of frequency and like the capacitance, it is assumed that the material between the two specified wires is homogeneous and of the same material as the wire's insulating material. The equation used to estimate this parameter is equation 4.42 in "_Analysis of Multiconductor Transmission Lines_", by Clayton R. Paul, and gives its result in S/m.  

This analysis can be run using the `conductance_parameter()` function from `CommAnalysis.py` and takes the following arguments:
* send_wire: A Wire object (electrical) for the send path.
* return_wire: A Wire object (electrical) for the return path.

An example showing how to calculate the conductance parameter using a tether design is shown below:

### Code 
```
from tethercad.tether_analysis.TetherDesign import Layer, Wire, RoundTetherDesign
from tethercad.calculation_libraries.CommAnalysis import conductance_parameter

# Construct a kapton insulated copper wire
conductor = Layer("copper", "Conductor", 0.25)
insulator = Wire("electrical", "kapton", "Kapton Wire", 0.15, innerLayer=conductor)

# Arrange the wires in a list
wireList = [insulator, insulator, insulator, insulator]

# Build the layers of the tether
core = Layer("fep", "Core", 0.25, color="black")
memLayer = Layer("fep", "Wires", 0.1, innerLayer=core, memberList=wireList)
strength_layer = Layer("vectran_kuraray_ht", "strength_layer", 0.15, innerLayer=memLayer)
abrasionLayer = Layer("ptfe", "abrasion", 0.2, innerLayer=strength_layer)

# Pass to a tether design object
tether = RoundTetherDesign("Example", abrasionLayer, 100)

# List of wires to use
wireList = [tether.getLayerAtPath("L3M1L1"), tether.getLayerAtPath("L3M3L1")]

# Calculate unit length impedance 
conductance = conductance_parameter(wireList[0], wireList[1])
print("Conductance: {} S/m".format(conductance))
```
### Output 
![Screenshot 2024-01-09 at 7 43 38 PM](https://github.jpl.nasa.gov/storage/user/10303/files/39e45eee-f736-478c-84cc-a7fba9f85a26)


# Spooling Analyses

There are five spooling analyses within the SpoolAnalysis module. These analyses determine the capacity of a tether design on a spool with given dimension, or determine the outer diameter/width of a spool necessary to fit a given tether while constraining either the width or outer diameter. Each analysis is listed below:

* Squarepack Spool Capacity: Determines the length of a passed tether that can fit on the spool by approximating perfect level winding.
* Hexpack Spool Capacity: Determines the length of a passed tether that can fit on the spool by approximating the the tether as a helix by stacking hexagons.
* Average Margined Spool Capacity: Determines the length of a passed tether that can fit on the spool by averaging the Square and Hex Pack spool capacities. Returns the margined capacity if desired. 
* Determine Spool Width: Increases the width of a spool until the passed tether fits, given outer and inner diameters.
* Determine Spool OD: Increases the outer diameter of a spool until the passed tether first, given width and inner diameter. 
* Spool Volume: Calculates the volume of a spool given inner diameter, outer diamaeter, and width.

## Spool Representation

Spools generally have three dimensions, but there is a variety of nomenclature for these dimensions. TetherCAD uses the following names for the dimensions of a spool:

* Inner Diameter (ID), the diameter of the dimension the innermost layer of tether is wrapped around. Often referred to as the "barrel" of the spool. 
* Outer Diameter (OD), the diameter of the large sides of the spool. Often referred to as the flange of the spool.
* Width, the distance between the inside of the flanges. Often referred to as the traverse of the spool. 

An illustration is provided for clarity:

![SpoolRepresentation](https://github.jpl.nasa.gov/storage/user/10303/files/c097a08e-7ea4-4a70-8ea6-fea15a164359)

## Squarepack Spool Capacity

This analysis estimates the amount of a given tether design that can fit on a given spool by approximating perfect level winding. The wires are perfectly stacked on top of each other like stacking squares as shown in cross-section below:
![Screenshot 2024-01-10 at 6 58 48 PM](https://github.jpl.nasa.gov/storage/user/10303/files/5761426d-b10a-4640-b3f4-9d9b1e3c5d12)

The squares are rotated around the spool at each of their radii from the center axis, the circumference is calculated, and all of the circumference values are summed to give the total length of tether that this spool can fit. This analysis can be run using the `squarepack_spool_capacity()` function found in `SpoolAnalysis.py`, returns the capacity in meters, and takes the following arguments:
* innerDiameter: The inner diameter (ID) of the spool in mm. 
* outerDiameter: The outer diameter (OD) of the spool in mm.
* spoolWidth: The width of the spool in mm. 
* tether: The RoundTetherDesign object to use to estimate the spool's capacity. 

An example of using the analysis and its output can be seen below:

### Code
```
from tethercad.tether_analysis.TetherDesign import Layer, Wire, RoundTetherDesign
from tethercad.calculation_libraries.SpoolAnalysis import squarepack_spool_capacity

# Construct a kapton insulated copper wire
conductor = Layer("copper", "Conductor", 0.25)
insulator = Wire("electrical", "kapton", "Kapton Wire", 0.15, innerLayer=conductor)

# Arrange the wires in a list
wireList = [insulator, insulator, insulator, insulator]

# Build the layers of the tether
core = Layer("fep", "Core", 0.25, color="black")
memLayer = Layer("fep", "Wires", 0.1, innerLayer=core, memberList=wireList)
strength_layer = Layer("vectran_kuraray_ht", "strength_layer", 0.15, innerLayer=memLayer)
abrasionLayer = Layer("ptfe", "abrasion", 0.2, innerLayer=strength_layer)

# Pass to a tether design object
tether = RoundTetherDesign("Example", abrasionLayer, 100)

# Estimate the spool capacity
capacity = squarepack_spool_capacity(tether.minBendRadius*2, 100, 300, tether)
print("Spool capacity: %fm" % capacity)
```

### Output
![Screenshot 2024-01-10 at 7 14 12 PM](https://github.jpl.nasa.gov/storage/user/10303/files/90146ee4-8c4a-4cc3-b832-e6446626646e)

## Hexpack Spool Capacity

This analysis is another analysis that estimates the capacity of a spool for a given tether design. However, since perfect level winding can be very difficult to achieve, this analysis approximates the capacity of a spool by considering the wrap tether similar to stacking hexagons. As a result, each tether wrap fits into the gaps between two below it. An cross-section of this behavior can be seen below:

![Screenshot 2024-01-10 at 6 51 16 PM](https://github.jpl.nasa.gov/storage/user/10303/files/32808863-f06f-4484-a7af-ad880208dcb9)

Like the squares, each wrap patterned this way is rotated around the spool at its radius from the center axis and the circumference is calculated. The sum of these circumferences represents the length of the tether that can fit on the spool, returned in meters. 

This analysis can be run using the `hexpack_spool_capacity()` function from `SpoolAnalysis.py` and takes the following arguments:
* innerDiameter: The inner diameter (ID) of the spool in mm. 
* outerDiameter: The outer diameter (OD) of the spool in mm.
* spoolWidth: The width of the spool in mm. 
* tether: The RoundTetherDesign object to use to estimate the spool's capacity. 

An example using this function with a tether design and the resulting output can be seen below:

### Code 
```
from tethercad.tether_analysis.TetherDesign import Layer, Wire, RoundTetherDesign
from tethercad.calculation_libraries.SpoolAnalysis import hexpack_spool_capacity

# Construct a kapton insulated copper wire
conductor = Layer("copper", "Conductor", 0.25)
insulator = Wire("electrical", "kapton", "Kapton Wire", 0.15, innerLayer=conductor)

# Arrange the wires in a list
wireList = [insulator, insulator, insulator, insulator]

# Build the layers of the tether
core = Layer("fep", "Core", 0.25, color="black")
memLayer = Layer("fep", "Wires", 0.1, innerLayer=core, memberList=wireList)
strength_layer = Layer("vectran_kuraray_ht", "strength_layer", 0.15, innerLayer=memLayer)
abrasionLayer = Layer("ptfe", "abrasion", 0.2, innerLayer=strength_layer)

# Pass to a tether design object
tether = RoundTetherDesign("Example", abrasionLayer, 100)

# Estimate the spool capacity
capacity = hexpack_spool_capacity(tether.minBendRadius*2, 100, 300, tether)
print("Spool capacity: %fm" % capacity)
```

### Output
![Screenshot 2024-01-11 at 11 29 06 AM](https://github.jpl.nasa.gov/storage/user/10303/files/53169da4-fe04-4718-b01f-df19fecf60af)

## Average Margined Spool Capacity

It is unlikely though that either hex or square packing will be perfect when winding a given tether onto a spool. The tether will stack on top of the lower layer exactly in some cases and fall into the gaps in others. An example of a wrapping pattern that is thought to be more realisitc can be seen in the cross section below:

![Screenshot 2024-01-11 at 11 42 10 AM](https://github.jpl.nasa.gov/storage/user/10303/files/37c9a5bc-7a64-4c41-899c-40c74e9d3f89)

As a result, the average margined spool capacity uses the square and hex packing analyses and computes their average, with the goal of better estimating the capacity of a spool when this is the case. Additionally, it allows the user to specify an acceptable margin, acting as a knockdown factor on the estimate. The results of this analysis with a 30% margin is 0.7 times the actual results of the average. This is helpful when a factor of safety is wanted on a spool design. 

The `average_margined_spool_capacity()` function can be found in `SpoolAnalysis.py`, returns the resultant capacity in meters, and takes the following arguments:
* innerDiameter: The inner diameter (ID) of the spool in mm. 
* outerDiameter: The outer diameter (OD) of the spool in mm.
* spoolWidth: The width of the spool in mm. 
* tether: The RoundTetherDesign object to use to estimate the spool's capacity. 
* packMargin: (Optional) The amount of margin to place on the capacity estimate. 0.5 Corresponds to 50%. Default is 0. 

An example using this analysis to estimate the capacity of a spool for a tether design, with 20% margin is shown below:
### Code 
```
from tethercad.tether_analysis.TetherDesign import Layer, Wire, RoundTetherDesign
from tethercad.calculation_libraries.SpoolAnalysis import average_margined_spool_capacity

# Construct a kapton insulated copper wire
conductor = Layer("copper", "Conductor", 0.25)
insulator = Wire("electrical", "kapton", "Kapton Wire", 0.15, innerLayer=conductor)

# Arrange the wires in a list
wireList = [insulator, insulator, insulator, insulator]

# Build the layers of the tether
core = Layer("fep", "Core", 0.25, color="black")
memLayer = Layer("fep", "Wires", 0.1, innerLayer=core, memberList=wireList)
strength_layer = Layer("vectran_kuraray_ht", "strength_layer", 0.15, innerLayer=memLayer)
abrasionLayer = Layer("ptfe", "abrasion", 0.2, innerLayer=strength_layer)

# Pass to a tether design object
tether = RoundTetherDesign("Example", abrasionLayer, 100)

# Estimate the spool capacity
capacity = average_margined_spool_capacity(tether.minBendRadius*2, 100, 300, tether, packMargin=0.2)
print("Spool capacity: %fm" % capacity)
```

### Output
![Screenshot 2024-01-11 at 11 41 13 AM](https://github.jpl.nasa.gov/storage/user/10303/files/b1178313-68d3-4d88-b081-4e35030734a4)

## Determine Spool Width

This analysis determines the dimensions of a spool necessary to fit a specified tether design by keeping its OD and ID fixed while growing the width. It uses the average margined spool capacity analysis as its capacity estiamte at each iteration, and compares the capacity against the length property of the passed RoundTetherDesign object. 

This analysis takes the following arguments:
* tether: The RoundTetherDesign object as a tether design
* innerDiameter: The fixed innerDiameter of the spool
* outerDiameter: The fixed outerDiameter of the spool
* packMargin: (Optional) The amount of margin to place on the capacity estimate. 0.5 Corresponds to 50%. Default is 0. 
* verbose: (Optional) Wehther to print spool dimension information. Defaults to True.

This analysis can be called using the `determine_spool_width()` function from `SpoolAnalysis.py`, and an example using this analysis to size the width of a spool for a given tether design with zero margin can be seen below:

### Code 
```
from tethercad.tether_analysis.TetherDesign import Layer, Wire, RoundTetherDesign
from tethercad.calculation_libraries.SpoolAnalysis import determine_spool_width

# Construct a kapton insulated copper wire
conductor = Layer("copper", "Conductor", 0.25)
insulator = Wire("electrical", "kapton", "Kapton Wire", 0.15, innerLayer=conductor)

# Arrange the wires in a list
wireList = [insulator, insulator, insulator, insulator]

# Build the layers of the tether
core = Layer("fep", "Core", 0.25, color="black")
memLayer = Layer("fep", "Wires", 0.1, innerLayer=core, memberList=wireList)
strength_layer = Layer("vectran_kuraray_ht", "strength_layer", 0.15, innerLayer=memLayer)
abrasionLayer = Layer("ptfe", "abrasion", 0.2, innerLayer=strength_layer)

# Pass to a tether design object
tether = RoundTetherDesign("Example", abrasionLayer, 100)

# Estimate the spool capacity
capacity = determine_spool_width(tether, tether.minBendRadius*2, 300)
```

### Output
![Screenshot 2024-01-11 at 12 15 09 PM](https://github.jpl.nasa.gov/storage/user/10303/files/6a64d291-d362-43c7-aa61-49cd22edca6e)

## Determine Spool OD

This analysis determines the dimensions of a spool necessary to fit a specified tether design by keeping its width and ID fixed while growing the OD. Ituses the average margined spool capacity analysis as its capacity estiamte at each iteration, and compares the capacity against the length property of the passed RoundTetherDesign object. 

This analysis takes the following arguments:
* tether: The RoundTetherDesign object as a tether design
* innerDiameter: The fixed innerDiameter of the spool
* width: The fixed width of the spool
* packMargin: (Optional) The amount of margin to place on the capacity estimate. 0.5 Corresponds to 50%. Default is 0. 
* verbose: (Optional) Wehther to print spool dimension information. Defaults to True.

This analysis can be called using the `determine_spool_od()` function from `SpoolAnalysis.py`, and an example using this analysis to size the width of a spool for a given tether design with zero margin can be seen below:

### Code
```
from tethercad.tether_analysis.TetherDesign import Layer, Wire, RoundTetherDesign
from tethercad.calculation_libraries.SpoolAnalysis import determine_spool_od

# Construct a kapton insulated copper wire
conductor = Layer("copper", "Conductor", 0.25)
insulator = Wire("electrical", "kapton", "Kapton Wire", 0.15, innerLayer=conductor)

# Arrange the wires in a list
wireList = [insulator, insulator, insulator, insulator]

# Build the layers of the tether
core = Layer("fep", "Core", 0.25, color="black")
memLayer = Layer("fep", "Wires", 0.1, innerLayer=core, memberList=wireList)
strength_layer = Layer("vectran_kuraray_ht", "strength_layer", 0.15, innerLayer=memLayer)
abrasionLayer = Layer("ptfe", "abrasion", 0.2, innerLayer=strength_layer)

# Pass to a tether design object
tether = RoundTetherDesign("Example", abrasionLayer, 100)

# Estimate the spool capacity
capacity = determine_spool_od(tether, tether.minBendRadius*2, 150)
```

### Output
![Screenshot 2024-01-11 at 12 14 23 PM](https://github.jpl.nasa.gov/storage/user/10303/files/29bbd07a-cd76-4fea-a8ac-6f2604829fe4)

## Determine Spool Volume

This analysis uses the dimensions of a spool (ID, OD, Width) to quickly calculate the amount of volume available for a tether. It returns the volume in $mm^{3}$ and takes the following arguments:
* outerDiameter: Outer diameter of the spool in mm.
* innerDiameter: Inner diameter of the spool in mm.
* spoolWidth: Width the spool in mm.

This analysis can be run using the `determine_spool_vol()` function in `SpoolAnalysis.py` and an example of its use can be seen below:
### Code
```
from tethercad.calculation_libraries.SpoolAnalysis import determine_spool_vol

vol = determine_spool_vol(200, 100, 150)
print("Volume available for tether: %f mm^3" % vol)
```

### Output
![Screenshot 2024-01-11 at 12 21 31 PM](https://github.jpl.nasa.gov/storage/user/10303/files/b109ea1c-77f2-4e9d-a160-1283f36251c9)

