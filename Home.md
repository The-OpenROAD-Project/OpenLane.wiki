Welcome to the OpenLANE wiki!

# FAQs

**This is dedicated to the frequently asked questions and should get you started with the basics of the flow**

## Why am I getting a segfault during PDN when updating to openlane:rc5/mpw-one-a?
<details>
  <summary>Answer!</summary>

Check this issue: https://github.com/efabless/openlane/issues/124

</details>

## Why is my openlane:rc4 configurations not working in openlane:rc5?
<details>
  <summary>Answer!</summary>

rc5 (current OpenLANE master) and rc4 (previous OpenLANE master) are using two different concepts of cell padding. rc4 is modifying the LEF, while rc5 is relying on OpenROAD to handle the cell padding. Also, rc4 is using the standalone version of openDP while rc5 is using the one integrated inside the OpenROAD app. This affects the concept of PL_TARGET_DENSITY and while in rc4 it was preferred to have PL_TARGET_DENSITY=(FP_CORE_UTIL-(5\~10)/100). Now, in rc5 it is preferred to be PL_TARGET_DENSITY=(FP_CORE_UTIL+(1\~5)/100). FP_CORE_UTIL should be relaxed as well as it became more representative of the actual core utilization, which wasn't so much the case earlier. So, the perception of these two variables as well as CELL_PAD changed between rc4 and rc5 which necessitates a change in the configurations of almost every single design. CELL_PAD should be 4~6 for the skywater libraries in rc5, unlike rc4 which was 8.

For a clearer answer check [this](https://github.com/efabless/openlane/wiki/Home/#why-am-i-seeing-placement-failed-errors-in-detailed-placement-or-cant-handle-congested-design-during-routing)

</details>


## What is the difference between `CLOCK_PORT` and `CLOCK_NET`?
<details>
  <summary>Answer!</summary>

`CLOCK_NET` is used for CTS mainly (if it's undefined, we use the value given to `CLOCK_PORT` instead, so if they both have the same value no need to have `CLOCK_NET` defined). However, `CLOCK_PORT` is mainly used for STA and when sourcing the `base.sdc` file. We did this to allow STA and CTS to run on different sets of clocks. One use-case would be if you don't want to do Clock Tree Synthesis by the flow for a specific clock net/port, however, you still want to include it when calculating the tns and wns of the design.

To get more flexibility in STA, you can create a custom sdc file and include it in the design directory then point to it in the config.tcl file of your design using:
```tcl
set ::env(BASE_SDC_FILE) $(DESIGN_DIR)/the_name_of_the_file.sdc
```

</details>

## Why am I seeing `placement failed` errors in detailed placement or `can't handle congested design` during routing?
<details>
  <summary>Answer!</summary>

Usually, the more cells in your design, the more likely that it would get congested, the less you need to set `FP_CORE_UTIL`. 

`CELL_PAD` is stdcell specific thing to keep space around the cell to easily access the pins while routing (so the higher the CELL_PAD the less the actual utilization). Typically for rc5/develop CELL_PAD  for the skywater libraries should be 4~6. 

You might find [this](https://github.com/efabless/openlane/wiki#what-is-the-difference-between-fp_core_util-and-pl_target_density) useful as well. Most of the time the solution to all congestion and failed placement errors is to reduce the `FP_CORE_UTIL` and then change `PL_TARGET_DENSITY` to reflect that. [This sheet](https://github.com/efabless/openlane/blob/master/regression_results/benchmark_results/SW_HD.csv) should give you a sense of what to set `FP_CORE_UTIL` and `PL_TARGET_DENSITY` for a specific design based on its proximity in the cell count to any of these 40 designs.

Also, make sure to check [this](https://github.com/efabless/openlane/wiki#what-to-do-if-the-flow-failed-in-any-of-the-steps-from-floorplan-up-to-routing). For more details on how to get around that
</details>


## Why am I getting n-well related DRC violations from magic when using the latest version of the skywater-pdk?
<details>
  <summary>Answer!</summary>
There could be two explanations for this:

- You're running the latest pdk version with an openlane version from rc1 to rc4.
- You're using a later version but you have `MAGIC_DRC_USE_GDS` is set to `0`.

Either way, this is a fake DRC violation that shows up. If you go to logs/magic/magic.drc, you will find the following violation in all the designs: All nwells must contain metal-connected N+ taps. This happens because the abstract views are used in OpenLANE's DRC in both situations mentioned above, and in the LEF file the tap cells are connected by name. But, if you run DRC on the resulting GDS-II, you won't see this violation as the tap cells will be indeed connected.

- For point 1, the solution would be simply showing a warning that these specific violations might be fake if you already have tap cells in your design.
- For point 2, consider using the GDS by setting `MAGIC_DRC_USE_GDS` to `1`.

</details>

## How Can I install the PDK on MacOS?
<details>
  <summary>Answer!</summary>

Follow the instructions given by the amazing Mitch Bailey [here](https://skywater-pdk.slack.com/archives/C016UL7AQ73/p1604754202059400?thread_ts=1604715444.054100&cid=C016UL7AQ73)

You can also find this [thread](https://github.com/efabless/openlane/issues/30) helpful.

*Note*: If you're not in the slack workspace already, join now! https://invite.skywater.tools
</details>

## Why am I unable to run Diode insertion strategy 2 on Skywater-pdk?
<details>
  <summary>Answer!</summary>
   What diode insertion strategy 2 does is that it inserts fake diodes for each pin in each cell in the design. Then, in the end, it runs the antenna checks, and if a pin has an antenna violation, its fake diode is replaced by a real diode, and then the GDS is generated.

   However, for the current version of the skywater-pdk, the libraries don't have fake diodes. So, you won't be able to use this strategy with the skywater-pdk. We were planning on adding a custom cell to the open_pdks setup. Still, it's not very high in our list of priorities given that there is really much gain between strategy 2 or 1 (for all that matters, strategy 1 is much more reliable) because you are inserting the same number of extra cells and compromising the same area. However, strategy 2 is as reliable as the antenna checker could be. On the other hand, strategy 1 is as reliable as spraying diodes at each pin regardless of the antenna checker.
</details>

## How to add a clockless design?
<details>
  <summary>Answer!</summary>
  
First, you need to follow the steps for adding a design, as indicated [here](https://github.com/efabless/openlane/blob/master/designs/README.md).
  
  Then, in your design configurations `config.tcl`, you should add the following configurations:
```tcl
set ::env(CLOCK_PERIOD) 0
set ::env(CLOCK_TREE_SYNTH) 0
```
Since many clockless designs are tiny designs, you may want to check [this](#how-to-add-a-small-design) as well.

More about design configuration files [here](https://github.com/efabless/openlane/blob/master/designs/README.md).

More about configuration variables [here](https://github.com/efabless/openlane/blob/master/configuration/README.md).
</details>

## How to add a small design?
<details>
  <summary>Answer!</summary>

  First, you need to follow the steps for adding a design, as indicated [here](https://github.com/efabless/openlane/blob/master/designs/README.md).

  If the design is too small (<300 cells), then some problems are expected with placement So, you should go into the configurations of the design for this (PDK, PDK_VARIANT), and manipulate the target density and floorplanning, for example:
```tcl
set ::env(FP_CORE_UTIL) 5
set ::env(PL_TARGET_DENSITY) 0.5
```
The idea is to have low utilization and at the same time a decent value for the density. You can use absolute sizing in the floorplanning as another way of achieving that. Then, either way, you'll have to start changing those configurations until some values work for you. For this, you may want to use the [exploration script](https://github.com/efabless/openlane/blob/master/regression_results/README.md).

If your design doesn't have a clock, make sure to check [this](#how-to-add-a-clockless-design) as well.

You might need to also go to the main configurations of the design and add the following configuration:
```tcl
set ::env(PL_SKIP_INITIAL_PLACEMENT) 1
```

One last thing, the flow is currently smart enough to adjust the power grid to fit the size of the design, but just in case this didn't work, you might want to start considering changing the pdn configurations, for example:
```tcl
set ::env(FP_PDN_VOFFSET) 4
set ::env(FP_PDN_VPITCH) 15
set ::env(FP_PDN_HOFFSET) 4
set ::env(FP_PDN_HPITCH) 15
```

More about design configuration files [here](https://github.com/efabless/openlane/blob/master/designs/README.md).

More about configuration variables [here](https://github.com/efabless/openlane/blob/master/configuration/README.md).
</details>

## What to do if the flow failed in any of the steps from floorplan up to routing?
<details>
  <summary>Answer!</summary>

There are two reasons for this to happen:
- First, one of the tools might be buggy, and you should issue a bug report on the repo [here](https://github.com/efabless/openlane/issues)
- Second, this is a bad design configuration problem that could be solved.
  - This design may be small, which causes problems with the power grid, in which case check [this](#how-to-add-a-small-design)
  - The design might be too congested, which implies high FP_CORE_UTIL or high PL_TARGET_DENSITY. more about those [here](https://github.com/efabless/openlane/blob/master/configuration/README.md)

For re-configuring the design, follow the steps explained under this [question](#how-to-get-to-0-drc-violations).

</details>

## How to get to 0 DRC violations?
<details>
  <summary>Answer!</summary>

If the design passes the flow smoothly but with DRC errors, or the design is too congested to pass the flow, then an exploration is needed. 

To set up a design-configuration exploration:
- Choose the parameters on which you will run the exploration. We suggest to choose one or all from the following list:
  - FP_CORE_UTIL 
  - PL_TARGET_DENSITY
  - CELL_PAD
  - SYNTH_MAX_FANOUT
  - GLB_RT_ADJUSTMENT

To learn about those configurations, their ranges, and all the other configurations you can change, refer to [this](https://github.com/efabless/openlane/blob/master/configuration/README.md). 

- Write an exploration script like this one:

```
FP_CORE_UTIL=(40 50)
PL_TARGET_DENSITY=(FP_CORE_UTIL/100-0.1)
CELL_PAD=(4 6)

variant="
set ::env(PDK_VARIANT) sky130_fd_sc_hd
"
```

This will allow the exploration script to run all the different combinations of those variables on all the values that you provided. More on the exploration scripts [here](https://github.com/efabless/openlane/tree/master/regression_results/README.md).

A suggested process that worked effectively for us, so far:
- reduce FP_CORE_UTIL and PL_TARGET_DESNSITY together until you converge to 0, or you reach a point at which the violations start to increase again.
- Sweep SYNTH_MAX_FANOUT=(4 5 6 7 8 9 10)

After creating the exploration script, you should run:
```bash
python3 run_designs.py -d <design name> -t explore_design -r <point to the exploration script>
```

You can automatically delete all runs, delete tmp directory, compress one or all of the produced files using the flags of run_designs.py explained [here](https://github.com/efabless/openlane/tree/master/regression_results/README.md), and you will still keep your results summary under [./regression/results/](https://github.com/efabless/openlane/tree/master/regression_results).

You might want to modify flow.tcl by adding an ``` exit ``` after ``` run_routing ``` since the tritonRoute reported violations are indicative of the final result. This should save a lot of time during exploration. 


After your exploration is finished. You can view the summary of the results under [./regression/results/](https://github.com/efabless/openlane/tree/master/regression_results) use the updateDesignsConfigs.py script to automatically update the design configuration safely. More [here](https://github.com/efabless/openlane/tree/master/designs/README.md#update-design-configs-for-a-pdkpdk_variant-pair-after-an-exploration)

</details>


## Why am I getting different results?
<details>
  <summary>Answer!</summary>


Most probably, you are using a different version of one of the tools, the pdk, open_pdks, or openlane itself. If you're running natively make sure you build the right versions of the tools found under [./docker_build/docker](https://github.com/efabless/openlane/tree/master/docker_build/docker).
    
Make sure you checkout to the right hash/tag/branch mentioned in the README for [skywater-pdk](https://github.com/efabless/openlane/tree/master/README.md#setting-up-the-pdk-skywater-pdk) and [open_pdks](https://github.com/efabless/openlane/tree/master/README.md#setting-up-the-pdk-skywater-pdk).

Make sure you followed the build instructions correctly. 

Finally check the recency of the results and compare them against the commit history of openlane (maybe it's a different version of openlane). 

</details>


## How to view the layout?
<details>
  <summary>Answer!</summary>

   You can view the layout using one of the following tools:

   - [Magic](https://github.com/RTimothyEdwards/magic).
   - [Klayout](https://www.klayout.de/). 

   The necessary technology files you might need should be under the sky130A/libs.tech/ after its installation by open_pdks.

</details>

## Are there more libraries?
<details>
  <summary>Answer!</summary>

   Yes! But they are still being integrated into the [skywater-pdk](https://github.com/google/skywater-pdk). They will be supported by openlane once they are out and tested.

</details>

## I'm unable to clone with ssh
<details>
  <summary>Answer!</summary>

try using https for cloning:

skywater-pdk:
https://github.com/google/skywater-pdk.git

open_pdks:
https://github.com/efabless/open_pdks.git

openlane:
https://github.com/efabless/openlane.git.

</details>

## Why am I unable to run open_pdks?
<details>
  <summary>Answer!</summary>

  Make sure to run this before following the setup instructions.

```bash
  export PDK_ROOT=<absolute path to where skywater-pdk and open_pdks will reside>
```

  Make sure you have [Magic](https://github.com/RTimothyEdwards/magic) installed in your machine.
  
  
</details>

## Docker vs Native?
<details>
  <summary>Answer!</summary>

We preferred to start developing with the Docker because it's a contained environment in which we control the versions of all the tools. Therefore for the cleanest build process, we strongly advise following our docker build instructions.

We are planning to have a guide and a setup environment for running natively soon. However, for now, if you want to run natively, make sure you build the right versions of the tools found under [./docker_build/docker](https://github.com/efabless/openlane/tree/master/docker_build/docker).

Make sure you followed the build instructions correctly. 

</details>



## What is the difference between FP_CORE_UTIL and PL_TARGET_DENSITY?
<details>
  <summary>Answer!</summary>

The core utilization percentage (FP_CORE_UTIL) is used during floorplanning and determines the die area; in case of a logic block, it's basically equal to the (total area of logic cells)/(die area)The target placement density (PL_TARGET_DENSITY), which varies from 0.0 to 1.0 is used during global placement. Intuitively*, it's a measure of how close the cells are placed to each other, low values meaning further from one another, higher values meaning closer. 0.3-0.4 is usually a good range to keep cells far enough and allow diode insertion.* The exact equation would be more complex to explain as the placer models cells as electric charges used in the electrostatic equation ([here](https://vlsicad.ucsd.edu/Publications/Journals/j126.pdf) is the paper if you're interested tho!).

</details>

