# Version 1.0.x
<p align="center">
<img src="https://raw.githubusercontent.com/rbaron/b-parasite/main/img/resized/img1.jpg" height=500>
</p>

## Sensors
* Soil moisture
* Ambient temperature and humidity
* Battery voltage

# Version 1.1.x
This version has an additional light sensor using a [photoresistor](https://en.wikipedia.org/wiki/Photoresistor) (aka LDR), introduced in [rbaron/b-parasite#6](https://github.com/rbaron/b-parasite/pull/6). [This table](https://github.com/rbaron/b-parasite/pull/6#issuecomment-926789974) contains a few light measurements.

All other sensors from version 1.1.x are unchanged.

# Version 1.2.x
This version substitutes the photoresistor from version 1.1.x for a [ALS-PT19](https://everlighteurope.com/ambient-light-sensors/7/ALSPT19315CL177TR8.html) phototransistor. This was done in [rbaron/b-parasite#18](https://github.com/rbaron/b-parasite/pull/18).
The phototransistor has a few advantages over the photoresistor:
* Surface-mounted, so it can be automatically assembled
* [RoHS](https://en.wikipedia.org/wiki/Restriction_of_Hazardous_Substances_Directive) compliant

All other sensors from version 1.2.x are unchanged.

# nRF Modules
All versions support one of the two nRF modules:
- [E73-2G4M08S1C](https://www.ebyte.com/en/downpdf.aspx?id=445), based on the nRF52840
- [E73-2G4M08S1E](https://www.ebyte.com/en/product-view-news.html?id=1035), based on the nRF52833