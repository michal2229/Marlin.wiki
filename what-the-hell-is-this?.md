This is Marlin 2 with my changes to for heavily modded Anet A8 Plus.

Most of the changes come from [bigtreetech github](https://github.com/bigtreetech/BIGTREETECH-SKR-mini-E3/tree/master/firmware/V2.0/Marlin-2.0.8.2.x-SKR-mini-E3-V2.0), modified with my adjustments for the printer (which I now call Ander A38 Plus) and updated to keep it closer to upstream Marlin.

Anet A8 Plus was modded as described:
* SKR Mini E3 V2.0 - very nice and silent board, even quieter than my Prusa i3 MK3S+ in stealth mode
* V6 hotend
* MK8 extruder adjusted to work with V8 (I had to print some parts, now it's mostly made of polycarbonate instead of aluminum)
* 450W 230V bed heater controlled via mechanical relay (helps a lot with printing polycarbonate), goes to 200 deg C in a few minutes but high voltage interference messes with the display sometimes
* more powerful and quieter PSU (and bigger, some chassis cutting and drilling was needed to fit it), but doesn't have much to do since I have bed heater connected to mains now
* BLTouch
* Noctua industrial fans and custom fan duct
* DryLin linear bearings
* stiffer belts
* steel bed plate
* 3D printed soft bed rod holders to dampen bed vibrations
* some screws to regulate X axis rod holders distance
* OctoPrint on RPi Zero W2 + Pi camera with C/CS mount modded to see IR (not the HQ version) + IR light
* some other tweaks here and there, like softer feet and inverted Z axis motors positions just for fun (they're above the screws now...)