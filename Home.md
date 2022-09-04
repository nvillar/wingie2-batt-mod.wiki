## Parts List

* [Sparkfun LiPo Charger/Booster](https://www.sparkfun.com/products/14411)
* Thin LiPo battery (must no thicker than 3.6mm!)
    * Option 1, used below: [550mAh, 35.5x62x3.2mm](https://www.amazon.com/gp/product/B09DPQD1F8/)
    * Option 2, untested: [500mAh, 34x50x3mm](https://www.amazon.com/gp/product/B0B3MPXG5V/)
* [Latching push-button](https://www.amazon.com/DIYhz-Self-locking-Latching-Button-Switch/dp/B07DWS195R) (7mm max hole diameter recommended)
* [Hook-up wire](https://www.amazon.com/Hook-up-Wire-Spool-Set-22AWG/dp/B01LZ6078M/)
* [Wide Kapton tape](https://www.amazon.com/Polyimide-Tape-Temperature-Electrical-Application/dp/B07HB9M3ZP/)
* [Double-sided Kapton tape](https://www.amazon.com/Double-Sided-Polyimide-Tape-1Width/dp/B07J5VMMZD/)

## Tools
* Flush wire cutters
* Scalpel
* Soldering iron
* Desolder braid
* Small file
* Scissors

## Schematic

The idea is to cut the trace that would normally go from the USB-C connector into the 5V net of the Wingie 2 circuit, so that instead of powering the circuit directly it instead charges a battery. The output of the battery, regulated to 5V, is then connected to the 5V net. A latching-push button can disable the battery output, turning off the Wingie but allowing the battery to be charged when connected. USB data transfer is unaffected. 

![image](https://user-images.githubusercontent.com/15879262/188335285-72800000-849b-4ef4-b3ad-1f2f7a54b7fa.png)

