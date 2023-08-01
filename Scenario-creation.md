## Overview

To create short action videos, we are using the Matlab Automated Driving Toolbox (ADT).

First, we get a road.  We have pre-built roads (e.g., road_020).  At this time, it is best to use one of these pre-built roads.

The ADT has an app called the Driving Scenario Designer (DSD).  This is an interface that allows us to place assets on a road visually.  It also has panels that come that set the orientation, velocity, of moving objects.  You also add a camera location through this app.  Dave implemented a large set of functions that convert the DSD output into a format that we can render with PBRT.

After initializing the Scenario, we export it.  This creates a Matlab file that we will very slightly modify to use our subclass of the driving scenario object.  Our subclass provides the interface to ISET3d methods.

An example of a file that has been output from the DSD is initialPAEBTest.m in 'isetauto/data/scenes/road/road_020'.  That file has been (slightly) modified by replacing one call that looks roughly like this:

     scenario = drivingScenario('StopTime', 5, 'SampleTime', 0.25);

To

    scenario = ia_drivingScenario('StopTime', 5, 'SampleTime', 0.25);

The ia_drivingScenario is the subclass with the needed hooks.

## Side notes

We would like to build simple roads that come from [OpenDrive format](https://www.opendrive.com/) files. but we are not quite done with that.  Zhenyi can do it manually, but we don't have a purely automated way of going through the export and conversion.  Zhenyi does something with Blender.

