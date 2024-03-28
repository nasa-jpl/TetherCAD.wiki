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

Oftentimes during the construction of tethers, the members are effectively wrapped around the inner layer in a helical pattern. This can be for a number of reasons, such as to prevent these members from seeing strain when the tether is loaded. As a result the layer class has the optional "helix_angle" argument which sets the helix angle of the member. The following figure illustrates a top-down cross section of a tether design, pointing out the helix angle. An angle of 90 degrees corresponds to no wrapping. 

![Screenshot 2024-01-25 at 4 24 01 PM](https://github.jpl.nasa.gov/storage/user/10303/files/e82c38c4-fea2-4cc2-909a-8d805ed5b5c0)

This angle is used in conjunction with the length of the overall tether to calculate the length of each specific member. This can be used to estimate how much of a given wire is necessary for a tether design, and has an effect on the resistance, mass, and strength values of the tether design. 

### Geometry Definition

When layers are first created, their constructor defines the geometry of the layer. This includes properly sizing it to fit any members, organizing the members within the layer, and solving any collisions. The position of each member within a geometry is tracked in both polar and Cartesian coordinates, recorded by the member itself. It is important to note that the geometry definition does _not_ guarantee an optimal geometry configuration, but reasonably adjusts and sizes layers until everything fits.

#### Scaling the Start Radius
This process first starts by determining a logical radius, referred to as the member start radius, that allow the members to fit radially within this layer. At a high level: it checks whether the members fit by iteratively placing them, summing the angle taken by each if they are assumed tangent to each other. If this angle sum does not exceed $2\pi$, then the members fit at this radius. Otherwise, the start radius is increased by a configurable step size, and the process starts again.

The following figure illustrates this process in detail. Theta 0-4 are calculated by defining each triangle between tangent members and the center, and solving. The angle between the last and first member is calculated by summing their radii, $r_{1}$ and $r_{2}$ in the figure, (even if there is space between them) and using the same triangle method as before. This estimated angle is also summed with theta 0-4. At this point, the initial polar and equivalent Cartesian coordinates for the members have been set, along with all layers below the members in the tree. If the sum of these angles exceeds $2\pi$, then the start radius is increased and the process starts again. 

![Screenshot 2024-01-22 at 6 09 10 PM](https://github.jpl.nasa.gov/storage/user/10303/files/b83cde51-4fbd-414b-b421-8655c97346db)

#### Filling Extra Space

If the sum of the angles calculated by the start-radius process is less than $2\pi$, the remainder is divided amongst the members and this result is added to the angle component of the polar coordinates of each. The coordinates of all layers below these members in the tree are also updated accordingly. At this point, the cross section will look something like the following figure:

![Screenshot 2024-01-22 at 6 12 29 PM](https://github.jpl.nasa.gov/storage/user/10303/files/453c5c28-0403-4f7f-b408-4ffd8d00cc82)

#### Adjusting for collisions

At this point, it is possible that some collisions may exist between members. While the start radius scaling process ensures that members next to each other are not colliding, it does not ensure no collisions are present. As a result, each member is checked to be at least tangent to each other member in the list. If this check is failed, meaning the euclidean distance between the centers of two members is less than the sum of their radii, then a collision is detected. In order to solve collisions, a scale factor for all pairs of colliding members is calculated as $(r_{mem1} + r_{mem2}) / dist(mem1, mem2)$, where $r_{mem1}$ and $r_{mem2}$ are the radii of two colliding members, and $dist(mem1, mem2)$ is the euclidean distance between the centers of both colliding members. 

The largest of these scale factors is applied to the radius component of the polar coordinates of _all_ members within the layer, moving things outwards until all collisions are solved. The polar and equivalent Cartesian coordinates of the members and layers below them are updated by this process. 

#### Resizing the Layer

At this point, it is possible that the outer radius of the layer containing the members is not large enough to fully contain them, so it needs to be resized. The thickness of this layer is adjusted to be greater than or equal to the greatest sum of any member's radius, and its distance from the center of the tether design, resizing it to look similar to the following figure:

![Screenshot 2024-01-22 at 6 52 51 PM](https://github.jpl.nasa.gov/storage/user/10303/files/b57224f0-b52c-4292-9355-4211b8afc24c)

Once completed, the geometry of this layer is defined. This step by step process (excluding solving collisions) can be seen in the following animation:

![Untitled design](https://github.jpl.nasa.gov/storage/user/10303/files/37d9ceb2-81ca-4227-8db3-a4a64dddde7f)

### Copies & Layer Access

Any passed member and inner layers to a given layer object are deep copied by default. This is to ensure that distinct representations of each layer exist (even if the same object is reused) and to prevent issues from arising during the geometry definition by moving a single object. This functionality can be turned off if desired using an option in the Layer class's constructor, but is done so at the user's risk. 

In order to manage each of these copied objects: each layer in the tree is assigned a path value to represent its location and provide access. This is only done once the tree is added to a RoundTetherDesign object. A number of analyses, such as the DC power transmission analysis, takes these paths as an input. More information on these paths, how they are assigned, and helper functions can be found in the [RoundTetherDesign Class](https://github.jpl.nasa.gov/Tethers/Analysis/wiki/Geometry-Usage#roundtetherdesign-class) documentation. 

## Wire
Wires are common within electromechanical tethers, and as a result a special designation of the Layer class, referred to as `Wire`, is used to represent them. Wires in this case can be of two types: electrical, and optical. This special designation is used to make them easily identifiable within the tree (as they are needed for several analyses) and to allow wire objects to be built automatically from databases containing size/material information. Currently, wires are approximated within the tool as solid-core, but stranded wires are often used for applications such as AC power and support for them may be added in the future. 

### Electrical Wires

Electrical wires, representing wires that transmit electricity, are made of two basic components in TetherCAD: a conductor (inner) layer, and an insulation layer. While wires in other applications may have a variety of other layers providing additional strength and shielding, adding these additional layers is left to the user to keep the wire class as generic as possible. 

### Optical Wires

Optical wires, representing fiber optic cable, are made of three basic components in TetherCAD: an innermost core layer, a cladding layer, and an insulation layer. The sizing of the core/cladding layers tend to follow a few industry standards, so they are classified with an additional keyword: singlemode or multimode. This additional classification determines the sizing of the individual layers based on standards.Currently, there is not any analyses that estimate the effective communication data rate of these fiber optic cables, but they are considered in the strength and minimum-bend-radius analyses.  

## RoundTetherDesign

The entirety of a tether design is represented using the RoundTetherDesign objects. While the tree of Layer objects represents the design of a cross section, this object encapsulates the entire design. There are other formats for tether designs, such as coaxial and flat designs, which may be added in the future. However at the moment the RoundTetherDesign is the only design paradigm used in the system. This object is used to manage the tree by performing functions such as assigning paths, contains the final tree, and provides helper functions that the user or other pieces of TetherCAD utilize to analyze the given design. 

# Database Design

The database system within TetherCAD has the overall purpose of providing material properties for analyses that need them, allowing the user to use existing wire and optical fiber designs, enforces consistent units, and provides traceability for how the results are calculated. An overview of the database system has already been given in a past section, so this section will talk about the overall database design. 

The database system within TetherCAD was designed to be simple to use and provide a number of convenience functions for the user when working with material properties and units. Each individual database is represented as a specially formatted .csv file for storage and as a [pandas](https://pandas.pydata.org/) DataFrame within the tools to promote compatibility with multiple other libraries. Entries into the databases have their specified units automatically converted to the defaults within the system removing the need for users to ensure that units across material and wire database entries are consistent. 

The database is accessed via a `DatabaseControl` object which is a singleton, meaning that only one of these objects is allowed to exist across the entire process. This is to ensure that analyses and tether designs are all using the same versions of the wire/material database, are computing in the same units, etc. On initial instantiation, this object searches in the databases folder of the TetherCAD installation directory for any files with a name matching a specific format, and loads these databases into the tools. More information on modifying and adding database files can be found in the [Database Usage](https://github.jpl.nasa.gov/Tethers/Analysis/wiki/Database-Usage) section of the wiki.

## Different Database Formats

Currently, there are two different kinds of databases within the tools. The first is the material database. As specified in the database system overview, this database provides material properties to analyses. The second type is wire databases. These databases are used to represent wire catalogs within TetherCAD, which can be used to add existing wires into tether designs. Each of these databases should provide a link to where the data came from, allowing the values to be traced back to a specific source for later use. 

### Material Database - Representative Materials

Mentioned previously in the material database documentation is the concept of a representative material. Different analyses within TetherCAD make use of a number of different material properties, some of which are not easily available from manufacturer datasheets or online databases. As a result this information is autofilled from a representative material. The properties of this material are determined using a collection of materials from the same type such as polymers, metals, aramids, etc. The values across all material properties of the collection are averaged, and the idea is to provide an estimate of a missing material property that is somewhat reasonable. 

Currently, there are 6 representative material types within TetherCAD:
* Polymers
* Metals
* Ferromagnetic (Ferromagnetic metals, which have greatly differing permeability properties)
* Glass
* Aramid
* Air (stand-in for empty space)

Every material entry within TetherCAD is currently categorized into one of these six categories. When one of these materials is used to autofill a value, a warning is issued to the user indicating which material and which property is being auto filled.  

## Unit Conversions

The database system also provides a number of functions for unit conversions. While not comprehensive, it provides conversions between a large number of common formats by effectively building a multiplier to move between the two. The `build_multiplier()` function returns a multiplier value to go from the unit to the default, specified as a string. This function uses regular expressions to parse the unit string to build a conversion factor when multiple units are included, such as converting "lb/ft to g/m". This identifies matching units from strings with the same formats and replaces each with a conversion factor stored within the database system. In the above example, when converting from "lb" to "g" the "lb" is replaced with $453.492$ and the "ft" is replaced with $0.3048$. The resulting string: "453.492/0.3048" is used to generate a multiplier using Python's `eval()` function. This process can also handle powers using the "^" character, as well as multiplication and division of different units.

The process for converting temperature values works differently however. Temperature values present as part of a larger unit, such as "K/m^2" can be converted to another format using a multiplier, but simply converting "K" to "C" does not work this way. As a result, this specific case is handled by its own set of functions.

The conversion multipliers from a given unit to other units is specified using a number of functions. Additional conversion functions can be added to the tools by following the same format, and updating the `get_conf_func()` function. In the future, it is likely this will take the form of a table system, to avoid the need for redundant functions to perform the conversion. 

# Analyses Design

With the two other main pieces of TetherCAD (geometry system and database system) used to construct tether designs, the analysis portion uses these designs to estimate key performance metrics of the tethers. The main advantages of these tethers is that they can provide a power transmission medium, a communication medium, and can support loads on either end. As a result, the analyses focus on providing estimations of characteristics in these three areas. 

The general workflow of the tools is to begin by defining a tether design, and then passing this design to any any analyses that should be run. This allows for much greater flexibility in the design of these analyses, and a key strength of the tool is that they can easily be built upon to compare designs or determine characteristics which provide the desired results. This is why many of the printouts from analyses need to be enabled/disabled.

The following sections will expand on the discussion of analyses that require a more detailed explanation than provided in their respective usage pages. 

## Strength Analysis 

An accurate calculation of the strength of complicated tether designs is difficult, as a large amount of modeling is necessary to account for interactions between members and layers. Additionally, many tethers use braided layers to add strength/electrical shielding, and accurately estimating the strength of these braids and their effect on other members/layers is also very difficult. Another issue comes into play when considering what exactly the "strength" of the tether should represent. Is it the ultimate tensile strength, the strength at which the first layer breaks, the strength at which a subset of layers/members that are absolutely necessary for operation breaks? 

To keep things general, and to operate with safety margin, TetherCAD considers the breaking strength of a tether to occur when _any_ layer within the tether design hits its yield strain. It is calculated using the material properties of the layers in the tether, and is presented as a set of estimated bounds using two different approaches. 

One of these approaches, namely the straight-run strength calculates the strength of the tether assuming that any helixed members are not allowed to unwrap when the tether elongates. This means that all layers experience load simultaneously, and will contribute to strength with a strain equal to the lowest yield strain of each layer in the tether. This is thought to be a more conservative estimate and as a result acts as the lower bound of the tether's estimated strength. 

Conversely, unhelix-strength approach calculates the strength of the tether assuming that any helixed members are allowed to unwrap themselves when the tether elongates. As a result, layers experience load once the overall tether elongation exceeds their length, and are at different places along their strain curve, contributing different amounts to the strength estimate. This is thought to be the less conservative estiamte and as a result acts as the upper bound of the tether's estimated strength. 

Both of these approaches treat the tether as a series of parallel springs, but calculate the elongation of the set of springs differently. Both are discussed in more detail in their following subsections. 

### Straight-Run Strength Design
The straight-run strength analysis within the system considers the layers as parallel springs that see load equally. This iterates through each layer, calculates its yield strain from the yield stress & young's modulus of its material, and calculates an effective spring constant using the layer's cross sectional area & material's young's modulus. 

It sums each of these spring constants into an effective estimated spring constant for the entire tether, and multiplies it by the minimum identified yield strain in order to estimate the strength of the tether. It also keeps track of the layer's specific spring constant in a list to provide per-layer contribution to the overall strength. 


### Unhelix Strength Design
The unhelix strength analysis works similarly to the straight run analysis in that it seeks to calculate the strength of the tether using estimated spring constants of each layer. However, this analysis works a bit differently from the straight-run strength as the strain each layer sees is put in terms of the total tether's elongation. 

This process begins by placing all of the layers in the tether design into a list, and then sorts them in ascending order of length. It then loops through this list calculating the yield strain of each layer, and uses its length and the length of the tether to determine the overall tether yield length needed to achieve that strain. The minimum of these length is used as the breaking length of the tether. 

Then, the list is looped through again, and only layers with a length of less than or equal to this tether yield length are considered. If a layer is under this yield length, the spring constant is calculated as the young's modulus of the layer material times the cross sectional area, divided by the length. The overall break force for this layer is calculated by taking the product the spring constant times the amount of stretch of the layer, and it is summed with the other layers to provide an overall total estimated strength. Like the previous analysis it also records per-layer data to determine how much each layer is contributing to the strength estimate. 

## AC Resistance

There are a number of different methods to estimate the AC resistance of a cable, and many of them apply most accurately to given frequency ranges of the signal. In reality, the AC resistance should approach the DC resistance as the frequency moves to zero. As a result, and to avoid needing to develop multiple AC-resistance solutions, TetherCAD uses the RAC - TED - ML approximation of an AC resistance factor, which is multiplied by the DC resistance to provide an estimated AC resistance. This approximation, described in "_Practical continuous functions for the internal impedance of solid cylindrical conductors_", by David W. Knight, estimates the AC resistance with a maximum error of $\pm 0.09$\%. More information, such as the equations and relevant pages from this work are discussed in the dedicated AC resistance section.

The individual equations involved will also be shown here for convenience. The first equation is the AC resistance factor $\Xi$. It is defined as the ratio of the AC resistance to the DC resistance, and can be approximated using the aforementioned approach by:
$$\Xi = {R_{ac} \over R_{dc}} = {r^{2} \over \(2\delta_{i}^{'} - \delta_{i}^{'^{2}}\) \(1+y\)}$$

Where $r$ is the radius of the cylindrical conductor, $\delta_{i}^{'}$ is a modified approximation for skin depth, and $y$ is a correction function.

The modified skin depth is a more accurate approximation of the skin depth at low frequencies, and is equation 9.2 from page 22 of the previously mentioned source. This value can be calculated using the following equation:

$$ \delta_{i}^{'} = \delta_{i}\[ 1 - exp\(-{r \over \delta_{i}}\)\] $$

The variable $\delta_{i}$ is the usual calculation for the skin effect, which is calculated using the resistivity $\rho$ and magnetic permeability $\mu$ of the conductor, as well as the frequency $f$ of the signal as:

$$ \delta_{i} = \sqrt{ {\rho \over \pi f \mu}} $$ 

The correction function, $y$ is calculated with the equation:

$$ y = {0.189774 \over \(1 + 0.272481\[z^{1.82938}-z^{−0.99457}\]^{2}\)^{1.0941 }} $$

Where $z$ is found to be:

$$ z = 0.62006 {r \over \delta_{i}} $$

Each of these equations can be found on page 31 of the source, and a discussion of their choice of methods is found in section 12 of the same source. 


# Future Work

This section briefly presents some potential avenues for future work on TetherCAD:

## Representative Tether Designs

These would be a set of included python files containing some existing designs/templates to help the user get started. They could be coupled with pre-run analysis data on these designs to also providing starting templates for different performance metrics, such as power efficiency or strength. 

## AC Power Analysis

This feature is already in progress, but it would provide single phase & three phase AC power analysis using the existing RLCG transmission line model of the tether. The overall format of these analyses will be the same as the DC power analysis, with some additional constraints imposed by the use of the RLCG model. 


## OOK Communication Analysis

This is another in-progress feature. It uses the existing RLCG analysis to estimate the data rate for on-off keying methods while keeping the estimated bit error rate (BER) below a certain threshold. The initial implementation of this is finished but the approach needs to be debugged and results need to be verified as a relatively correct estimation.

## QAM with OFDM Comm Analysis

This feature would add a data rate analysis for quadrature amplitude modulation (QAM) with orthogonal frequency division multiplexing (OFDM) while keeping the estimated BER below a certain threshold. This was originally completed in an early version of the tools and needs porting to the current version. 

## Stranded Cable Support

Currently, wires within the tools are approximated using solid-core cables. This would add the ability to use stranded cables (in the analysis, not viewable in illustration) for AC power or communications calculations. 

## Additional Geometry Flexibility

The existing geometry system is able to handle a wide array of round tether designs. However, it does not guarantee that the organization of the members/layers within the design are optimal. Some future work may add the ability to manually change the position of members in a design. 

## Stranded Cable Support

Currently, the system approximates all wires, stranded or solid as solid. As stranded cables tend to different resistance properties (more for DC, less for high-frequency AC), as well as different mass estimates/flexibility: direct support for stranded conductors may be added in the future.

## Tether Geometry Flexibility

TetherCAD only supports the definition of round tether designs formed by organizing members and layers radially. Other designs methodologies such as ribbon cable or flat tethers may be added in the future, and analyses will be adapted to the different format. 

## GUI for Initial Designs

TetherCAD was designed to be a python library to allow for easy use and to allow users to build their own methods on top of the existing definition and analysis functionality. However, for defining simple designs it may be beneficial to provide a graphical interface to get new users started. Future work may define a small python-based GUI that supports making simple designs. 

