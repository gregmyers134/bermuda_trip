# Mavericks / Pillar Point bathymetry

Area: 3.5 km x 2.5 km, 37.478 to 37.500 N, 122.525 to 122.485 W.
Coordinates: NAD83 / UTM zone 10N (EPSG:26910), metres.
Heights: metres NAVD88, negative below datum. This is not chart datum (MLLW).

| File | What it is |
|---|---|
| `mavericks_topobathy_1m_navd88.tif` | Seafloor and land elevation, 1 m cells, values unchanged from the source |
| `mavericks_data_source_1m.tif` | Where each cell came from (codes below) |
| `mavericks_bathymetry_map.png` | Shaded map with contours and a depth profile along the ramp |

Source codes: 1 = sonar/lidar survey, 2 = interpolated (no survey), 3 = Pillar Point Harbor
survey 2009 (USACE), 4 = 2014 lidar.

## Limits

- The sonar soundings are 2 m apart. The 1 m grid is a resampling and adds no detail underwater.
- On the open coast in this area, seafloor deeper than 10 m is fully surveyed. From 5 to 8 m,
  69% is; from 3 to 5 m, 32%; shallower than 3 m, 5%. The rest is interpolated and smooth.
- The surveys are from about 2006 to 2011. Sand moves; rock mostly does not.
- Not for navigation.

## Source

USGS CoNED topobathy DEM, Central Coast of California (compiled 2017), from NOAA Digital Coast:
https://www.fisheries.noaa.gov/inport/item/55319

Full tile (18 x 34 km):
https://noaa-nos-coastal-lidar-pds.s3.us-east-1.amazonaws.com/dem/CA_Central_CoNED_DEM_2017_8657/CentCA_north_Topobathy_CoNED_1m_B1.tif

Source soundings (tiles 10SEG430475, 430490, 445475, 445490):
https://noaa-nos-coastal-lidar-pds.s3.amazonaws.com/laz/geoid18/2612/index.html
