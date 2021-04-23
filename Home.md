**Welcome to the CoordinateConversionUtility wiki!**

***

# Command Reference

## DEFAULTS

`.\CoordinateConverterCmd.exe CN87ut`
returns
`47°48.75'N, 122°17.50'W`

`.\CoordinateConverterCmd.exe "47 48.75N, 122 17.50W"`
returns
`47°48.75'N, 122°17.50'W`


## COMMAND -GRID

`.\CoordinateConverterCmd.exe -grid CN87ut`
returns
`47°48.75'N, 122°17.50'W`

`.\CoordinateConverterCmd.exe -grid CN87ut -grid`
returns
`CN87UT`

`.\CoordinateConverterCmd.exe -grid CN87ut -dd`
returns
`47.81250°, -122.29167°`

`.\CoordinateConverterCmd.exe -grid CN87ut -ddm`
returns
`47°48.75'N, 122°17.50'W`

`.\CoordinateConverterCmd.exe -grid CN87ut -dms`
returns
`N 47°48'45.0", W 122°17'30.0"`


## COMMAND -DD

`.\CoordinateConverterCmd.exe -dd "47.81250,-122.29167"`
returns
`47.81250°, -122.29167°`

`.\CoordinateConverterCmd.exe -dd "47.81250,-122.29167" -grid`
returns
`CN87ut`

`.\CoordinateConverterCmd.exe -dd "47.81250,-122.29167" -ddm`
returns
`47°48.75'N, 122°17.50'W`

`.\CoordinateConverterCmd.exe -dd "47.81250,-122.29167" -dms`
returns
`N 47°48'45.0", W 122°17'30.0"`

## COMMAND -DDM

`.\CoordinateConverterCmd.exe -ddm "47 48.75N, 122 17.50W"`
returns
`47°48.75'N, 122°17.50'W`

`.\CoordinateConverterCmd.exe -ddm "47 48.75N, 122 17.50W" -grid`
returns
`CN87ut`

`.\CoordinateConverterCmd.exe -ddm "47 48.75N, 122 17.50W" -dd`
returns
`47.81250°, -122.29167°`

`.\CoordinateConverterCmd.exe -ddm "47 48.75N, 122 17.50W" -ddm`
returns
`47°48.75'N, 122°17.50'W`

`.\CoordinateConverterCmd.exe -ddm "47 48.75N, 122 17.50W" -dms`
returns
`N 47°48'45.0", W 122°17'30.0"`

## COMMAND -DMS
`.\CoordinateConverterCmd.exe -dms "N47 48 45.0, W122 17 30.0"`
returns
`N 47°48'45.0", W 122°17'30.0"`

`.\CoordinateConverterCmd.exe -dms "N47 48 45.0, W122 17 30.0" -grid`
returns
`CN87ut`

`.\CoordinateConverterCmd.exe -dms "N47 48 45.0, W122 17 30.0" -dd`
returns
`47.81250°, -122.29167°`

`.\CoordinateConverterCmd.exe -dms "N47 48 45.0, W122 17 30.0" -ddm`
returns
`47°48.75'N, 122°17.50'W`

`.\CoordinateConverterCmd.exe -dms "N47 48 45.0, W122 17 30.0" -dms`
returns
`N 47°48'45.0", W 122°17'30.0"`


# Revision
Dot NET 5.0 - 23Apr21