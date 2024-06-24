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
from tether_analysis.TetherDesign import Layer, Wire, RoundTetherDesign
from calculation_libraries.PowerAnalysis import dc_power_transmission_analysis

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

# Find wires in this design
powerWireList = tether.findWires("electrical")
send_names = [powerWireList[0], powerWireList[2]]
return_names = [powerWireList[1], powerWireList[3]]

# Run a DC Power Analysis
efficiency = dc_power_transmission_analysis(tether, 500, 1000, send_names, return_names, True)
```

### Output
![Screenshot 2024-03-04 at 6 20 39 PM](https://github.jpl.nasa.gov/storage/user/10303/files/40abf80f-bf81-42c0-8ec2-c77834f51e30)
