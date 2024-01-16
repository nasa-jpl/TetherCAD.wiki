In addition to electrical characteristics, a number of functions exist to provide useful information for communication/frequency dependent behavior of the tether design. These are the beginning portion of a larger effort to provide analyses informing on AC power transmission and data rate estimates for wires in a given tether design, however many of these analyses are not yet complete or verified and are not included as a result. 

# RLCG Transmission Line Model
An RLCG transmission line is used to model the tether for future use in communications/AC power analyses. In order to simplify this model however, the following assumptions are made:
* Wires used are identical, mixing of different wire sizes/materials is not allowed. This is to keep the estimation of the system simple. 
* It is assumed that the dielectric/magnetic characteristics of material between two wires matches the insulation material of the two wires. 
* For communications, only a pair of wires may be used, other wires are not considered as part of the model.

A depiction of this model can be seen in the following figure (Credit Mathworks, https://www.mathworks.com/help/simrf/ref/rlcgtransmissionline.html):

![image](https://github.jpl.nasa.gov/storage/user/10303/files/fb6b6e6f-089c-44e2-aaed-ad9230bf6a28 "RLCG Model Depiction")


The resistive portion of the RLCG model is frequency dependent, using an AC resistance analysis specified in "_Practical continuous functions for the internal impedance of solid cylindrical conductors_", by David W. Knight, specifically the RAC - TED - ML approach from page 31. It also uses equations from "_Transmission Lines and Lumped Circuits_" by Giovanni Miano and Antonio Maffucci.

The inductance, capacitance, and conductance portions are asymptotic and calculated using equations from "_Analysis of Multiconductor Transmission Lines_" by Clayton R. Paul. The specific pages/equations used are specified by comments at each function in `CommAnalysis.py`.

There are five analyses currently provided by `CommAnalysis.py`: one AC resistance calculation and the calculations of the four parameters as part of the RLCG model. 

# AC Resistance

The AC resistance analysis uses the RAD - TED - MC approach previously mentioned to estimate the resistance of a wire path due to the skin effect at a given frequency. It calculates the AC resistance factor, $\Xi = R_{ac} / R_{dc}$, which is used along with the DC resistance of the wire to find the AC resistance. Equations used to calculate $\Xi$ can be found on page 31 of "_Practical continuous functions for the internal impedance of solid cylindrical conductors_".

The AC resistance calculation takes in four arguments:
* Send wire: the wire object (electrical) used as a send path.
* Return wire: the wire object (electrical) used as a return path.
* Frequency: the frequency of the frequency of the signal in Hz. 
* Temperature: the temperature of the wires in celsius. 

An example calculating the AC resistance for a send/return path and its output are shown below:

## Code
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

## Output
![Screenshot 2024-01-05 at 4 55 05 PM](https://github.jpl.nasa.gov/storage/user/10303/files/41823476-5988-4702-a212-6dad74c2846a)

# Resistance Parameter

The resistance parameter analysis uses the AC resistance analysis and combines it with equations for the impedance and surface inductance to calculate the per-unit-length impedance of a tether design in Ohm/m. Equations 5.42 and 5.44 for the surface inductance and surface impedance can be found on pages 196 and 197 of "_Transmission Lines and Lumped Circuits_" by Giovanni Miano and Antonio Maffucci. The function `resistance_parameter()` can be found in `CommAnalysis.py` and takes the following arguments:
* send_wire: A Wire object (electrical) within a tether design to act as the send path.
* return_wire: A Wire object (electrical) within a tether design to act as the return path.
* frequency: The frequency of the signal in Hz.
* temperature: The temperature of the wires in celsius. 

An example calculating the per-unit-length impedance for a tether design is shown below:

## Code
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

## Output
![Screenshot 2024-01-08 at 6 26 27 PM](https://github.jpl.nasa.gov/storage/user/10303/files/86ba3b77-f641-4ffe-8ce8-99783daae0e2)


# Inductance Parameter

The inductance parameter analysis uses an equation for the asymptote of the inter-wire inductance with respect to frequency. This representation acts as an estimate of the per-unit-length inductance between the two specified wires, giving its result H/m. Equation 4.41 in "_Analysis of Multiconductor Transmission Lines_", by Clayton R. Paul. 

It can be accessed using the function `indutance_parameter()` from `CommAnalysis.py`, takes the following arguments: 
* send_wire: A Wire object (electrical) for the send path.
* return_wire: A Wire object (electrical) for the return path.

An example showing how to calculate this function using an example tether design can be seen below:

## Code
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

## Output
![Screenshot 2024-01-09 at 6 38 29 PM](https://github.jpl.nasa.gov/storage/user/10303/files/2180f724-9047-427c-a9b1-34bc0a3edb0e)

# Capacitance Parameter

Like the inductance parameter, the capacitance parameter approximates the per unit length capacitance without considering the frequency of the signal. This is calculated using equation 4.38 in "_Analysis of Multiconductor Transmission Lines_", by Clayton R. Paul. The assumption is made that the material separating the two wires are homogeneous, having the same material properties of both wire's insulation material. The result has a unit of F/m.  

The analysis can be run by calling `capacitance_parameter()` found in `CommAnalysis.py`, and has the following arguments:
* send_wire: A Wire object (electrical) for the send path.
* return_wire: A Wire object (electrical) for the return path.

An example of calculating the per-unit-length capacitance and its output is shown below:

## Code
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

## Output
![Screenshot 2024-01-09 at 7 13 53 PM](https://github.jpl.nasa.gov/storage/user/10303/files/1a157876-032e-4b0e-a87d-b868f9603959)


# Conductance Parameter

Like the capacitance and inductance parameters, the inter-wire conductance is estimated independent of frequency and like the capacitance, it is assumed that the material between the two specified wires is homogeneous and of the same material as the wire's insulating material. The equation used to estimate this parameter is equation 4.42 in "_Analysis of Multiconductor Transmission Lines_", by Clayton R. Paul, and gives its result in S/m.  

This analysis can be run using the `conductance_parameter()` function from `CommAnalysis.py` and takes the following arguments:
* send_wire: A Wire object (electrical) for the send path.
* return_wire: A Wire object (electrical) for the return path.

An example showing how to calculate the conductance parameter using a tether design is shown below:

## Code 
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
## Output 
![Screenshot 2024-01-09 at 7 43 38 PM](https://github.jpl.nasa.gov/storage/user/10303/files/39e45eee-f736-478c-84cc-a7fba9f85a26)