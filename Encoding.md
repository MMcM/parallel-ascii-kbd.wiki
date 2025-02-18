
## Diodes ##

The Sanders Assoc 722 keyboard uses diodes to do the ASCII encoding, together with DTL logic for the strobe control. (And shift masking, I believe. I don't think diodes alone are sufficient to do that.)

This board was reverse engineered in an article in the very first issue of _Byte_ magazine, "[Deciphering Mystery Keyboards](https://archive.org/details/byte-magazine-1975-09/page/n63/mode/2up)." (It pretty much only discusses this kind of keyboard. There is no mention of bit-serial encoding, raw scan codes, or of make and break codes.)

## TTL ##

The TEC EKA-9100 board does not have any programmable elements. All the encoding is done with 74-series TTL and a 555 timer to control the scan cycle.
([PCB and Schematic](https://archive.org/details/bitsavers_tec9650100awingsSep1974_20767226/page/n33/mode/2up)).

Similarly the Datamedia Elite 152x, whose [schematics](https://archive.org/details/bitsavers_datamediaDechnicalManual_2838598/page/n39/mode/2up) include country variants and jumper settings for various ASCII control choices.

## Micro Switch RW ##

(Similar discussion can be found on [Telcontar](https://telcontar.net/KBK/Micro_Switch/RW#components).)

Used in the RW-series and some SW-series. And example is the MiniBee terminal.
[Schematic](https://archive.org/details/bitsavers_beehiveMin_7000947/page/n77/mode/1up)
[Theory of Operation](https://archive.org/details/bitsavers_beehiveMin_7000947/page/n27/mode/2up)

A pair of chips for handling 2-of-N for each nibble of the scan code.

* `RW-10038` 8-to-4 encoder for `1`-`8`
* `RW-10039` 7-to-4 encoder for `9`-`F`

The schematic above shows the equivalent gates for these. The outputs are the bit representation of the particular input pin. One RW switch output selects the appropriate high nibble and the other the appropriate low nibble.

Two of each chip are needed for a full 8-bits. For just 7-bit, the second copy of the second chip is not needed.

## Micro Switch SW ##

(Similar discussion can be found on [Telcontar](https://telcontar.net/KBK/Micro_Switch/SW#encoding-MOS).)

Used in later SW-series and some early SD-series. Often made in Korea (part number ends with `K`).

A customized 2-of-N encoder. Used in the Xerox Diablo (`SW-20314` in `84SW12-2`), whose Maintenance Manual gives a common [pinout](https://archive.org/details/bitsavers_diabloprin20MantenanceManualDec78_11448172/page/n161/mode/2up). Also in the TI Silent Model 733 (`SW-20276` in `56SW5-2`). Variations include pin 25 as a different key press output; moving CTRL and SHIFT to 13 and 14 and then using 15 as a parity output.

Other chip numbers:

|Encoder |PCB     |Board   |Notes           |
|--------|--------|--------|----------------|
|SW-20253|SD-16201|69SD5-11|Burroughs TD-730|
|SW-20293|SD-16046|78SD5-5 |IBM PT-2        |
|SW-20306|SW-11234|55SW5-3 |NCR             |
|SW-20365|        |71SD12  |AES             |
|SW-20411|SD-16614|66SD5-1 |                |
|SW-20426|SW-11373|74SW12-5|                |
|SW-20478|SD-16192|78SD12-6|AM International|

Often paired with the `SW-10667` DTL Pulse Generator, which takes the strobe output and implements repeat. [pinout](https://archive.org/details/bitsavers_diabloprin20MantenanceManualDec78_11448172/page/n159/mode/1up).

## 40-pin Encoders ##

On-chip ROM maps matrix positions to ASCII codes, taking SHIFT and CTRL into account.

* NS [MM5740](https://archive.org/details/bitsavers_nationaldaMOSIntegratedCircuits_31346159/page/n361/mode/2up)/AAx, with /AAC, /AAD, and /AAE layout variants (at least that I have -- there was also a MM57499 with the same matrix inputs and TTL serial output).
* GI [AY-5-2376](https://archive.org/details/bitsavers_gidataShee_3612293/page/n17/mode/2up) and SMC KR2376 for 88 keys.
* GI [AY-5-3600](https://archive.org/details/bitsavers_gidataShee_3612293/page/n21/mode/2up) and SMC KR3600 for 90 keys. 3600 is the number of bits in the ROM. Plus there are similar (same pinout, different ROM contents) models like an SMC 3603.
* GI [AY-3-4592](https://archive.org/details/bitsavers_gidataShee_3612293/page/n31/mode/2up) for 128 keys.
* AMI S9201 Dynamic Keyboard Encoder, whose [datasheet](AMI-S9021.pdf) includes the format of the 91 punchcards (90 keys plus end card) used to customize the ROM.
* Tesla MH103, inside the Consul, a clone of some AMI chip, I believe.

## General Purpose Microcontroller ##

The Intel MCS-48 series was a popular choice for this.

## -12VDC for MOS ##

Some of the above single-chip encoders use CMOS and need -12V. They never need very much current, so a boost converter from USB +5VDC should be fine. The following have worked here:

* ±12V DC converter, like those with part number `DD1718PA` on [AliExpress](https://www.aliexpress.com/wholesale?SearchText=DD1718PA). Also found on eBay.
* A DC-DC isolating converter like the [Mornsun](http://www.mornsun-power.com/public/pdf/DCDC/B_D-1W.pdf) B0512S-1W.
* [PowerBRICK](https://digilent.com/shop/powerbricks-breadboardable-dual-output-usb-power-supplies/). Breadboard-friendly, but expensive.
