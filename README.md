# Four-Cylinder Engine CAD Assembly

A CAD project containing a SOLIDWORKS engine assembly and six component part files: piston, piston ring, crankshaft, connecting rod, connecting rod cap, and piston pin.

The original CAD filenames are preserved so that the supplied assembly can resolve its component references.

## Project files

| File | Description |
| --- | --- |
| [Engine_Assembley.SLDASM](cad/Engine_Assembley.SLDASM) | Main assembly |
| [1. Piston.SLDPRT](cad/1.%20Piston.SLDPRT) | Piston part |
| [2. Piston Ring.SLDPRT](cad/2.%20Piston%20Ring.SLDPRT) | Piston ring part |
| [3. Crankshaft.SLDPRT](cad/3.%20Crankshaft.SLDPRT) | Crankshaft part |
| [4 . Connecting Rod.SLDPRT](cad/4%20.%20Connecting%20Rod.SLDPRT) | Connecting rod part |
| [5. Connecting Rod Cap.SLDPRT](cad/5.%20Connecting%20Rod%20Cap.SLDPRT) | Connecting rod cap part |
| [6. Piston Pin.SLDPRT](cad/6.%20Piston%20Pin.SLDPRT) | Piston pin part |

## Open the assembly

1. Clone this repository, or download and extract the complete ZIP archive.
2. Keep all seven CAD files together in the `cad` directory.
3. Open `cad/Engine_Assembley.SLDASM` in a compatible version of SOLIDWORKS.
4. If prompted to locate referenced components, browse to the same `cad` directory.

The SOLIDWORKS version used to create the files has not been recorded. The repository contains the supplied native CAD files; assembly rebuild, motion, interference, and manufacturing checks have not been performed as part of this upload.

## Working with the files

- Edit the native CAD files in your CAD application, then commit the saved files with a description of the change.
- Keep component filenames stable, or update the assembly references when renaming files.
- `.gitattributes` treats the SOLIDWORKS files as binary assets.
- The local Autodesk Fusion shortcut is omitted because it points to an application installation rather than project geometry.

## License

No license has been selected for this project.
