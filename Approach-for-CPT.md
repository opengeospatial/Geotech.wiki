# What is a CPT?

Cone Penetration Testing (CPT) is a technique used to evaluate subsurface stratigraphy and material properties. An instrumented probe is advanced into the soil by direct-push techniques from a reaction system, which is often a heavy vehicle but may be an independent frame with soil reaction anchors. Measurements from probe sensors are recorded on the probe or transmitted in real-time to an up-hole data collection and processing system at frequent intervals. Unlike many other in-situ geotechnical investigation techniques, the system does not use rotary drilling. CPT is frequently used both independently and as a companion to borehole drilling. 
Cone penetration testing is used worldwide but is generally less common than rotary drilling and related testing (such as SPT) due to the ubiquity of drill rigs and the ability of drills to penetrate nearly all geomaterials for site characterization. CPT rigs may be mounted on skids, wheeled or tracked vehicles, or reaction frames which can be moved into place manually or using light vehicles and small equipment. Vehicles and frames may use earth anchors to provide reaction for the probe push system. CPT systems can also be deployed in marine environments using specialty systems.  
Most modern CPT probes are configured with sensors to measure the force acting on the cone tip, force acting on a nearby friction sleeve, pore water pressure, and probe vertical tilt (used primarily to evaluate the probe position and inclination for terminating a push if verticality is not well maintained). 

The technique has several advantages including:

- Probe sensors are generally robust and easy to check for proper calibration; measurements are often highly repeatable and less operator dependent than other techniques.
- Data is collected electronically at frequent time/depth intervals creating a near-continuous record. 
- The technique is relatively fast with a standard advance rate of 20mm/sec.
- Probes are available in several shapes and sizes for targeted applications. 
- The technique is well suited for both land and marine applications.
- Many systems are automated to varying degrees.
- Probes may be configured with a variety of additional sensors:
- o Multi axial or multiple location geophones (seismic wave speed; pressure and shear wave measurement)
- o Video cameras
- o Electrical conductivity or resistivity
- o Fuel fluorescence
- o Gamma radiation detectors
- o Magnetometers
- o Multiple friction sleeves

- Relative safety. 
- o Rigs are often enclosed with protection from weather, traffic, dust, and other conditions.
- o There are no rotating parts in the operational area greatly minimizing operator hazards

- Reaction force may come from dead-weight or a variety of anchoring systems
- Rigs exist in a wide range of sizes and configurations
- The operation results in relatively little disturbed ground and spoil and is well suited to environmentally sensitive sites.

CPT systems record near-continuous readings of measured sensor output. These readings are then processed using calibration conversions to engineering units, usually in real time during the advance of the probe for operator observation and reaction. Some probes have an onboard memory system and the probes are pushed and retrieved without real- time information [limiting issues related to wires and wireless commination]. 
Proprietary output files usually contain a variety of metadata, calibration information, and probe measurements. Additional supporting files may be created if standard testing is paused to conduct specialty time-domain tests at specified depths, such as pore water pressure dissipation tests or shear wave velocity tests. 
Recorded measurements are usually post-processed to develop a variety of engineering parameters based on calculations, theoretical, or empirical relationships.

Basic measurement output from modern electronic CPT systems includes:

- Time
- Depth [measured by an up-hole sensor] 
- Tip stress
- Sleeve friction
- Pore-water pressure*
- X-Y Inclination [measured by a pair of accelerometers]

Other measured real-time values could include the measured down pressure of the drive system from pressure transducers included in the hydraulic system. A common calculated real-time value is the Friction Ratio. 
The pore pressure is typically measured immediately behind the tip element at the cone shoulder (the u2 position). Some specialty cones have the pore pressure element at the cone nose tip (the u1 position) or behind the friction sleeve (the u3 position), though these are far less common in non-research [production] applications. The location of the pressure sensor element is usually included in the test metadata. 
The CPT test measurements are usually post-processed and information about the site location (coordinates and elevation) is often added into the file along with other site information, such as the sounding number, time, weather, rig idendification, etc. 
Complete depth-based post-processed output frequently includes corrected measurements and calculated parameter values:
- Time
- Depth [measured by an up-hole sensor] 
- Corrected Tip stress
- Friction Ratio
- Pore-water pressure
- X-Y Inclination [measured by a pair of accelerometers]
- Resistivity/Conductivity
- Seismic arrival times (P, S1, S2 waves at intervals)
- Correlated parameters (by one or more methods)
> - Soil Behavior Type (SBT)
> - Soil Material Index (Ic)
> - Effective Friction Ratio (phi prime)
> - Undrained Shear Strength (su)
> - Unit weight
> - Preconsolidation Stress (sigma prime sub p)
> - Yield Stress Ratio (YSR)
> - Lateral Stress Coefficient (Ko)
> - Constrained Modulus (D’)
> - Drained Young’s Modulus (E’)
> - Bulk Modulus (K’)
> - Subgrade Reaction Modulus (ks)
> - Resilient Modulus (ks)
> - Small Strain Shear Modulus (Gmax)
> - Coefficient of Permeability (k)
> - Coefficient of Consolidation (Cv)

Some specialty tests are performed at intervals during a regular CPT advance. Pore water pressure dissipation tests may include the time and a series of pore pressure measurements taken at a specific depth. These time-domain tests are typically conducted at selected depths (rather than at regular intervals) and may take a few minutes to several hours to complete. The test data is typically recoded in a separate CPT data file, at each depth where a test is conducted, with a different data structure, associated with the main data file by test ID.

Similarly, seismic tests may include the time and geophone response at a specific depth. Other specialty measurements (or data streams) may be recorded with the basic measurements with additional sensors on the probe, such as electrical conductivity or magnetometers. Similar to pore water pressure dissipation, the test data is typically recoded in a separate CPT data file at each depth where a test is conducted, with a different data structure, associated with the main data file by test ID.

A video feed from a camera mounted within the probe may be recorded as a separate data stream. Video cones are outfitted with depth encoders to include the depth on the video recording (which may be recorded separately as an analog or digital format companion file). 
Typically CPT logs contain the basic test data and dissipation and seismic data is processed separately and the calculated “results” (such as permeability (k) or pressure or shear wave velocity) are indicated on the log.

CPT operators often also have the capability to advance a soil sampler using the same reaction, advance system, and rods in an adjacent sounding. Samples are obtained and companion information from samples, such as photographs, moisture assessments, stratigraphic notes, soil identification and classification may accompany the digital record.

In addition to the advantages described for data acquisition in the field, the relative robustness of the data is useful for correlations and assessments of site variability. CPT data is often used to characterize site stratigraphy [with a high degree of confidence], model liquefaction potential, or to model the design performance of both deep and shallow foundation systems. Often, CPT measurements are correlated to traditional Mohr-Coulomb (phi-c) engineering design parameters, but some modern design techniques use direct-design from original measured CPT engineering values (without the correlation step). There are dozens of direct CPT design methods, making the exchange and interoperability of CPT data especially valuable for use when importing values into design software. 

![image](https://github.com/opengeospatial/Geotech/assets/17067226/4113d0e4-9872-47a3-ab21-a1b3d2d0b70d)

_CPT rods being added as a probe is advanced at a project site. Photo courtesy of Minnesota Department of Transportation._

![image](https://github.com/opengeospatial/Geotech/assets/17067226/608fde04-630a-4d24-a3e4-7de09d65e4b0)

_Operator controlling the push rate as a CPT probe is advanced and data is automatically recorded by a data acquisition system. Photo courtesy of Minnesota Department of Transportation._

![image](https://github.com/opengeospatial/Geotech/assets/17067226/3776ad84-649a-4d81-8eb3-6790bdc32da9)

_A medium-sized truck-mounted CPT direct-push rig characterizing soils near an existing culvert. The truck is leveled on a set of jacks and the cone is pushed from a location near the center of gravity of the carrier.  Photo courtesy of Minnesota Department of Transportation._

![image](https://github.com/opengeospatial/Geotech/assets/17067226/ffea4ac4-a7a6-4d7c-8e7d-4fd4be5f2962)

_A typical CPT output plot showing Sleeve Stress, Tip Stress, Friction Ratio, Pore Pressure and a calculated Soil Behavior Type (SBT). _
_Figure courtesy of Minnesota Department of Transportation_

The applicable US Standard is ASTM D5778-20, Standard Test Method for Electronic Friction Cone and Piezocone Penetration Testing of Soils


# Exposing CPT with the FROST Geotech Plugin

### Sensor

### ObservedProperty and DataStream

### BhCollarThing and BhTrajectory

### BhSampling and BhFeatureOfInterest

### Observation and result


# Instance diagram

In the first diagram, we see a set of three Datastreams and Observations on a single Sounding Point FoI sampled from a BoreholeTrajectory, with the following ObservedProperties:
- tip_resistance
- sleeve_friction
- pore_water_pressure_u2

[![cpt](https://github.com/opengeospatial/Geotech/assets/17067226/922859b3-607b-4bcf-8464-a5f42b160e40)](https://umltool.ogc.org/index.php?m=7&o=09276BA8-5200-498c-8568-97E76DB25460)

In the second diagram, we have added an additional sounding point (the next one in the depth series). This entails adding a new BH_Sampling and BH_FoI in addition to the three new Observations. These additions are shown in grey to distinguish them from the objects already displayed in the simpler diagram above.

[![CPT 2 Obs](https://github.com/opengeospatial/Geotech/assets/11915304/517cb8ff-755a-4430-970c-696f0f7b06fa)](https://umltool.ogc.org/index.php?m=7&o=FCB89BE3-48F7-42ee-97C9-E185205960B4)
