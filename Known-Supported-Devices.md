Based on user feedback, the following devices are known to work with this code:

* Patriot 8GB Supersonic Xpress (with PS2251-03 (2303) controller)

Based on user feedback, the following devices have been found to have a supported controller:

* Patriot 8GB Supersonic Xpress* ( Almost all now are 2307 on Amazon [bought 9 from all 9 sellers] )
* Kingston DataTraveler 3.0 T111 8GB
* Silicon power marvel M60 64GB
* Patriot Stellar 64 Gb Phison 
* [Toshiba TransMemory-MX USB 3.0 16GB (May ship with 2307)](https://github.com/adamcaudill/Psychson/issues/14)
* [Toshiba TransMemory-MX USB 3.0 8GB (May ship with 2307)](https://github.com/adamcaudill/Psychson/issues/14)
* [Kingston DataTraveler G4 64 GB](https://github.com/adamcaudill/Psychson/issues/4#issuecomment-59047366)
* [Patriot PSF16GXPUSB Supersonic Xpress 16GB](https://github.com/adamcaudill/Psychson/issues/4#issuecomment-59252969)
* [Silicon Power 32GB Blaze B30 (SP032GBUF3B30V1K)](https://github.com/adamcaudill/Psychson/issues/4#issuecomment-57919094)
* Kingston Digital 8GB USB 3.0 DataTraveler (DT100G3/8GB)* - Using PS2251-03 (By the way, the DriveCom.exe does not work for it, you need use Phison MPALL Tools to burn the firmware.)
* Verbatim STORE N GO 32GB USB 3.0
* Verbatim STORE N GO V3 8GB USB 3.0 (Only if the number under the barcode starts with 83-P12)

\* Sometimes ships with the PS2251-07 (See below)

Based on user testing, the following devices have a PS2251-03 (2303) controller but are not booting with the necessary firmware version 1.03.53:

* [SanDisk Ultra 16Gb USB 3.0 SDCZ48-016G](https://github.com/adamcaudill/Psychson/issues/4#issuecomment-58775959)

Devices known to be incompatible:

* *All Phison-based USB 2.0 devices*
* Kingston Digital 8GB/64GB USB 3.0 DataTraveler (DT100G3/8GB and /64GB) - Uses PS2251-07
* Kingston Technology 64GB USB 3.1 DataTraveler Micro 3.1 - Uses PS2251-07 (Tested 9pc: https://twitter.com/pascal_gujer/status/714240376865947649)
* Toshiba TransMemory-MX USB 3.0 32GB (single piece tested, 2307)

**Note:** The authors and contributors to the project make no guarantee that any specific device is supported. This information is provided on a best-effort basis and may be incorrect. The end user is responsible for any damages or loss as a result of apply patches or using custom firmware.

Also note that if you buy a confirmed device, you might not end up with one with the PS2251-03, as manufacturers seem to use different controllers even with same device models.