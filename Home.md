#  first version of the new database:

For this version I have used these documents:

http://tautona:8044/app/explorer.html#instance?uuid=2c85a74f-0d683d64-5adb6fa3-d57de51d-8b8f2e2f
http://eviewbox.sourceforge.net/JFR98/

## Patient table: (0010)

-Name
-ID
-BirthDate
-Sex
-Age
-Size
-Weight

## Machine table: (0008)

-ManufacturerModelName
-Study Description
-Series Description
-Acquisition Date
-Image date
-Study date
-Series date
-Study time
-Series time
-Acquisition time
-Image time
-Modality

## Type of Acquisition: (0018)

-Protocol Name
-Patient position
-Slice Thickness
-Repetition time
-Echo time
-Inversion time
-Magnetic Field Strength
-Gantry Tilt

## Relationship table:

-Position Reference
-Slice location
-Study ID
-Series number
-ImageComments


