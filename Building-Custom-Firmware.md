To build the custom firmware, open a command prompt to the "firmware" directory and run `build.bat`.

The resulting file will be at `firmware\bin\fw.bin`, which you can then flash to your drive.

It will also produce a `firmware\bin\bn.bin` file, which is the burner image equivalent of the code. This can be useful for quick testing (or if you do not have or cannot find a burner image for your drive, or you do not want to flash it).
