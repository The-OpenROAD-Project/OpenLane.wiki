# FAQs

**This is dedicated to the frequently asked questions and should get you started with the basics of the flow**

## What to do if the flow failed in any of the steps from floorplan up to routing?
<details>
  <summary>Answer!</summary>

There are two reasons for this to happen:
- First, one of the tools might be buggy, and you should issue a bug report on the repo [here](https://github.com/efabless/openlane/issues)
- Second, this is a bad design configuration problem that could be solved.
 - This design may be small, which causes problems with the power grid, in which case check [this](#how-to-add-a-small-design?)
 - The design might be too congested, which implies high FP_CORE_UTIL or high PL_TARGET_DENSITY. more about those [here](https://github.com/efabless/openlane/blob/master/configuration/README.md)

For the purpose of re-configuring the design, follow the steps explained under this [question](#how-to-get-to-0-violations?).

</details>

## How to add a small design?
<details>
  <summary>Answer!</summary>

  First you need to follow the steps for adding a design as indicated [here](https://github.com/efabless/openlane/blob/master/designs/README.md).

  If the design is too small (<300 cells), then some problems are expected with the power grid, because the default pitch and offset for the power grid may not fit inside the small die area of the design. So, you should go into the configurations of the design for this (PDK,PDK_VARIANT), and make it smaller by setting those variables, for example:

```tcl
set ::env(FP_PDN_VOFFSET) 4
set ::env(FP_PDN_VPITCH) 15
set ::env(FP_PDN_HOFFSET) 4
set ::env(FP_PDN_HPITCH) 15
```

More about design configuration files [here](https://github.com/efabless/openlane/blob/master/designs/README.md).

More about cofiguration variables [here](https://github.com/efabless/openlane/blob/master/configuration/README.md).
</details>