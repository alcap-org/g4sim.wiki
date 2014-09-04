g4sim
=====

Simulation toolkit based on Geant4 and ROOT 

### Installation
We assume that you have CMake installed (you can check with ```which cmake```) and have ROOT installed in AlcapDAQ.

Also, AlcapDAQ should be in a parallel directory to g4sim i.e:
```
- YourDir/
| - AlcapDAQ/
| | analyzer/
| | etc...
| - g4sim/
```

First, we need to clone the g4sim repository:
```
> cd YourDir
> git clone git@github.com:alcap-org/g4sim.git
```

Now, we will install a recent version of Geant4 so that we are all using the same version (this step will take a while):
```
> cd g4sim/
> ./install-geant4.sh
```

### Compilation

To compile g4sim:
```
> source env.sh
> cd cmake/
> cmake .
> make
```

### Running a First Example
In general, we will run our simulations in the alcap/ directory using Geant4 macros and configure files to define the geometry and input beam.

The steps to run g4sim are:
```
> cd ../alcap
> g4sim macros/test_run.mac
```

This should produce a visualisation like this:

TODO: Add Picture

Here is test_run.mac macro:
```
/control/getEnv ALCAPWORKROOT

# Get default settings
/control/execute {ALCAPWORKROOT}/macros/resetVerbose.mac
/control/execute {ALCAPWORKROOT}/macros/resetCut.mac

# Get visualisation
/control/execute {ALCAPWORKROOT}/macros/test_vis.mac <--- sets up the visualisation viewer

# Set Output
/g4sim/myAnalysisSvc/set_out_card output/output_default <--- the name of the output file

# Set Gen
/g4sim/gun/ResetGen               gen/gen_gam_tgt <--- use this generator

# Set Geo
/g4sim/det/ReloadGeo              geometry_1217 <--- use this geometry

#       For this run
/run/beamOn  1 <--- fire one particle

/vis/ogl/printEPS <--- print the resulting visualisation
```

The main thing to note here is that we have overloaded the default generator and geometry with our own. These two files are found in ```alcap/configure```.

### Generators
Here are the generators we currently have:

	gen_mum_up      # Generate muon from upstream before MuPC
	gen_gam_tgt     # Generate gamma from target position

In the example above, we used gen_gam_tgt. The file for this is given below, where many things are self-explanatory

```
        PhysicsList: QGSP_BERT

#General setting
        Type:      simple #(simple/stable/ion)
        Particle:  gamma #(e+/e-/deuteron/chargedgeantino/gamma/...)

#Default Direction
#                  Theta    Phi
#                  deg      deg
#       Direction: 0        180
#       ThetaSpread:        1.71887
#       PhiSpread:          180
#Default Momentum Amplitude
#                    MeV
#       MomAmp:      0.12178
#       MomAmp:      0.2447
#       MomAmp:      0.34427
#       MomAmp:      0.7789
#       MomAmp:      0.96401
#       MomAmp:      1.08578
        MomAmp:      1.40795
#Default Position     x    y   z
#                         mm   mm  mm
        Position:         0    0   0
        PosSpread:        100  100 100
#       PosLimit:         17.5

        RandMode:       none #(none/root)
        EnergyMode:     none #(root/histo/none)
#       PositionMode:   bRand #(uniform/root/none/gRand/uRand)
        PositionMode:   target #(uniform/root/none/gRand/uRand/target)
        DirectionMode:  uniform #(none/uniform/histo)
        ThetaMode:      none #(none/gRand/uRand)
        PhiMode:        none #(none/gRand/uRand)
        TimeMode:       none #(none/root)
        pidMode:        none #(none/root)
#Default Time
#                ns
        Time:    0
```

### Geometries
In the above example we used the configure file geometry_1217:

```
# The Segment which includes World should be put at the first line!!
        VerboseLevel    1

#ServiceName        ServiceType         FileName
        World           Simple              world_AlCap
        PSI             Simple              sub_all/subgeo_1217
```

which looks pretty simple, since all the geometry defintions are in ```subgeo_1217```. If you ever need to modify the geometry then look in subgeo_1217.

### Default Geometries and Generators
The default geometry is geometry_1217 and the default generator is gen_mum_up (which generates muons upstream of the target). These are defined in ```env.sh```:

```
GENFILEROOT=gen/gen_mum_up
GEOCARDROOT=geometry_1217
OUTCARDROOT=output/output_default
```

NB Because we have defaults you can also run g4sim like so:
```
> g4sim
> Idle> /run/beamOn 100
```

### Visualisation Commands
For visualisation, the macro test_vis.mac was used in the above example:
```
/vis/open OGLIX <--- you may need to change this to another visualizer (grep the output for "Current available graphics systems" to see which you can use)

/vis/geometry/list <--- lists the geometries you can draw
/vis/drawVolume <--- without an argument, draw the whole world, but can add a volume name (e.g. ChamberIn) to draw a specific part of the experiment 
#/vis/scene/add/volume ChamberIn <--- can also add other volumes

/vis/viewer/addCutawayPlane 0 5.5 0 cm 0 -1 0 <--- need a cutaway plane to see inside of the experiment
/vis/viewer/set/style s <--- draw in solid style (other option is 'wireframe')
/vis/viewer/set/viewpointThetaPhi 70 90 <--- rotate the viewing angle

/vis/scene/add/trajectories smooth <--- add smooth trajectories of the particles
/vis/scene/endOfEventAction accumulate <--- draw all trajectories on top of each other
```

There are lots of visualisation commands that can be used. Look in the [Geant4 manual](http://geant4.web.cern.ch/geant4/UserDocumentation/UsersGuides/ForApplicationDeveloper/html/ch08.html) or in ```alcap/macros/common/``` for ```vis.mac``` and ```setvis.mac``` for examples.

### Using the Output
An example ROOT macro that counts the number of photons that reach the Germanium detector is located in ```alcap/scripts```.

First, run edit ```test_run.mac``` by commenting out the lines for visualisation (```/control/execute {ALCAPWORKROOT}/macros/test_vis.mac``` and ```/vis/ogl/printEPS```) and setting the simulation to run for 10,000 photons.

This shouldn't take too long so once it's done do the following:
```
> cd scripts/
> root -l ExampleROOTMacro.C
```
which will print out the number of photons that reached the Germanium:
```
root [0] 
Processing ExampleROOTMacro.C...
There were 27 photons that reached the Germanium detector out of 10000
Acceptance = 0.0027
```
A list of what the branches mean can be found [here](MC_OutputBranches).

### Simulation Results
If you run a simulation that will be used by the rest of us, then make a folder in ```alcap/scripts``` and put all your ROOT macros, figures and a Markdown file with an explanation inside so that others can repeat and check your work.

See the example [here](https://github.com/alcap-org/g4sim/tree/master/alcap/scripts/GeCallibration) that we already have.

### Diagram
A figure to show how it works:  
![Flow Diagram](https://raw.githubusercontent.com/alcap-org/g4sim/master/docs/FlowDiagram.png "Flow Diagram")  

	
