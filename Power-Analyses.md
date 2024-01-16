The Power Analyses use any electrical Wire objects in a tether design to estimate the power transmission characteristics of the tether. For DC this estimate is straightforward, however for AC the specific materials and geometry of the tether design have an impact on the tether's transmission capabilities. Currently, the power analysis only consists of a DC power analysis, but an AC power analysis will be added in the future. 

The main metric from these power analyses is efficiency. Given a desired output power/tether voltage, what is the input power needed to achieve it and what is the transmission efficiency. Additional metrics, such as loss, current, and power dissipation in Watts/m can be viewed in the output of these analyses. 

# DC Power Analysis

Given a tether design, source voltage, desired power transmission, and a list of send/return paths, this analysis calculates the efficiency of the tether to deliver the desired power.

It requires the user to identify the send and return wires for the tether, by passing the layer paths of the desired wires in a pair of lists. The paths of available wires within a design can be found using the RoundTetherDesign.findWires() function. 

The analysis attempts to find a solution by formulating a quadratic equation using the total equivalent resistance of the tether, input voltage, desired output power as coefficients for a variable representing current: $R_{eq}i^2 - V_{in}i + P_{out} = 0$. An off the shelf solver is used to find the roots of this equation, and any real results represents a valid input current. Generally, two solutions will be returned. The first is a more stable solution, as increasing the current further results in a positive change, which is more efficient. The second is a less stable solution, as increasing the current further results in a negative change, and is much less efficient. 

The analysis returns the efficiency expressed as a percentage for each solution of the tether design's power transmission. Additionally, the analysis prints more specific information when the print results argument it set to true, and per-conductor information when the verbose flag is set to true. 

The DC power transmission analysis can be run using the function `dc_power_transmission_analysis()` from `PowerAnalysis.py`. It takes the following arguments:
* tether: The tether design for which to estimate the power.
* tetherVoltage: The input voltage of the tether (V).
* desiredPower: The desired power to transmit to a load on the other end of the tether
* send_paths: A list of layer paths corresponding to electrical `Wire` objects within the tether, used as the send path.
* return_paths: A list of layer paths corresponding to electrical `Wire` objects within the tether, used as the return path.
* print_results: (Optional) Whether or not to print the full results of the analysis. Defaults to True.
* temp: (Optional) The temperature of the conductors in Celsius. Defaults to 20.
* verbose: (Optional) Whether to print wire specific information if print_results is True. Defaults to False.
* analysis_name: (Optional) Takes a string to use to name the analysis in the output. Useful when running several for comparison. Defaults to "".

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