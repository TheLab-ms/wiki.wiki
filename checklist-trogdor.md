<a name="trogdor_instructions"></a>

# Trogdor Instructions

[![](media/11101b3bd567dc32583bf156aa89f2c620f2d78ec978e2bc2f58c3373a2cb2af/708px-trogdor_original_design.png)](media/11101b3bd567dc32583bf156aa89f2c620f2d78ec978e2bc2f58c3373a2cb2af/708px-trogdor_original_design.png "checklist:708px-trogdor_original_design.png")

------------------------------------------------------------------------

<a name="cost"></a>

## Cost

**We ask for a donation of \$1 per 15 minutes of cut time.**

[Donate on PayPal](https://www.paypal.com/donate/?hosted_button_id=HD8PMYK7JWF8N "https://www.paypal.com/donate/?hosted_button_id=HD8PMYK7JWF8N")

<a name="power_on"></a>

## Power On

1.  **Turn on machine**: large switch, right side of cabinet

2.  **Confirm blower is running and correct blast doors are open**: ducting will obviously be moving air

3.  **Turn on computer**: if it isn't already

4.  **Wait ~10s before opening Lightburn**: a background process needs to configure the laser first

5.  **Open Lightburn, wait for homing cycle**: the machine will automatically “home” itself i.e. confirm the position of each axis by driving motors to reach endstop sensors

<a name="prepare_to_cut"></a>

## Prepare To Cut

1.  **Pick a coordinate system**: you probably want to use absolute coordinates. See [the official docs](https://docs.lightburnsoftware.com/1.7/Reference/CoordinatesOrigin/# "https://docs.lightburnsoftware.com/1.7/Reference/CoordinatesOrigin/#")

2.  **Cut selected graphics (or not)**: sometimes it's helpful to enable “cut selected graphics” in Lightburn, sometimes not. Best to double check if it's enabled before a surprise either way.

3.  **Focus laser to workpiece**: use the `move` tab in Lightburn with the plastic focusing puck or macros from the `console` tab to jog to the right height for common material thicknesses

4.  **Test power/speed**: Pick some starting values by using a material test from the box on the top left lid of trogdor, cutting a new [material test pattern](https://docs.lightburnsoftware.com/1.7/Reference/MaterialTest "https://docs.lightburnsoftware.com/1.7/Reference/MaterialTest"), or referencing one from the [laser material library](laser-material-library "laser_material_library")

5.  **Align design to workpiece**: make sure everything fits as expected in x/y axes using Lightburn's frame button

<a name="cut"></a>

## Cut

1.  **Send it**: Run your job in Lightburn

2.  **Don't go far!**: You need to keep an eye on the laser during the entire job. When lasers catch things on fire, they tend to do so quickly.

<a name="power_off"></a>

## Power Off

1.  **Wait ~5 minutes**: Make sure the chiller has had time to cool down the tube, and the blower has fully evacuated any remaining fumes

2.  **Turn off machine**: large switch, right side of cabinet

<a name="troubleshooting"></a>

## Troubleshooting

- If Lightburn switches to the console tab and displays red error text in the console output, probably GRBL (the controller's firmware) has thrown an alarm. There is a macro called “Reset” on the console tab that will reset the alarm and re-home the machine.
