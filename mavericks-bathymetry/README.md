# Mavericks / Pillar Point bathymetry

Area: 3.5 km x 2.5 km, 37.478 to 37.500 N, 122.525 to 122.485 W.
Coordinates: NAD83 / UTM zone 10N (EPSG:26910), metres.
Heights: metres NAVD88, negative below datum. This is not chart datum (MLLW).

| File | What it is |
|---|---|
| `mavericks_topobathy_1m_navd88.tif` | Seafloor and land elevation, 1 m cells, values unchanged from the source |
| `mavericks_outer_ramp_sonar_1m_navd88.tif` | Outer reef only (on the ramp, west of about 122.505 W; water deeper than about 11 m), rebuilt from full-density sonar. True 1 m detail |
| `mavericks_data_source_1m.tif` | Where each cell came from (codes below) |
| `outer_ramp_comparison.png` | The two grids side by side on the outer ramp |
| `mavericks_bathymetry_map.png` | Shaded map with contours and a depth profile along the ramp |

Source codes for the full-area grid: 1 = sonar/lidar survey, 2 = interpolated (no survey), 3 = Pillar Point Harbor
survey 2009 (USACE), 4 = 2014 lidar.

## Limits

- In the full-area grid the sonar soundings are 2 m apart. The 1 m cells are a resampling and add
  no detail underwater. The outer-ramp file has a median of 5 soundings per 1 m cell.
- NOAA's full-density archive does not cover the shallow inner reef.
- On the open coast in this area, seafloor deeper than 10 m is fully surveyed. From 5 to 8 m,
  69% is; from 3 to 5 m, 32%; shallower than 3 m, 5%. The rest is interpolated and smooth.
- The sonar is from 2006 to 2007 and the lidar from 2009 to 2014. Sand moves; rock mostly does not.
- Not for navigation.

## Source

USGS CoNED topobathy DEM, Central Coast of California (compiled 2017), from NOAA Digital Coast:
https://www.fisheries.noaa.gov/inport/item/55319

Full tile (18 x 34 km):
https://noaa-nos-coastal-lidar-pds.s3.us-east-1.amazonaws.com/dem/CA_Central_CoNED_DEM_2017_8657/CentCA_north_Topobathy_CoNED_1m_B1.tif

Source soundings (tiles 10SEG430475, 430490, 445475, 445490):
https://noaa-nos-coastal-lidar-pds.s3.amazonaws.com/laz/geoid18/2612/index.html

Outer-ramp soundings: CSUMB Seafloor Mapping Lab surveys CC_BlockA05_quicksilver and
CC_BlockA06_quicksilver, October to November 2006, from NOAA:
https://www.ngdc.noaa.gov/ships/quicksilver/CC_BlockA06_quicksilver_mb.html
Method: median depth per 1 m cell, beams within 62 degrees of vertical, each survey line shifted
by up to 0.17 m to match the full-area grid. Independent passes over rock agree to about 0.09 m.
