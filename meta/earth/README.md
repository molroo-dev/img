# Earth elevation

NOAA NCEI ETOPO 2022, ice surface edition. [Dataset and citation](https://www.ncei.noaa.gov/products/etopo-global-relief-model). [Source subset](https://oceanwatch.pifsc.noaa.gov/erddap/griddap/ETOPO_2022_v1_60s.csv?z%5B0:30:10799%5D%5B0:30:21599%5D).

The gzip file contains 720 × 360 signed little-endian Int16 elevations in metres. Longitude increases eastward within each row from 1/120° E, and latitude increases northward from 90° S + 1/120°. Both axes have 0.5° spacing. Samples include negative elevations and use the ice sheet surface in polar regions.

## Korea and Japan

`korea-japan.bin.gz` supplements the global grid between 122–148° E and 24–46° N inclusive. Rows run south to north with 833 samples west to east at 1/32° intervals, 705 rows. Signed little-endian Int16 metres precede a separate Uint8 land coverage plane (0–255).

[NOAA NCEI ETOPO 2022 subset](https://oceanwatch.pifsc.noaa.gov/erddap/griddap/ETOPO_2022_v1_60s.csv?z%5B6720:1:8279%5D%5B7320:1:8999%5D) and [Natural Earth 1:10m land and lakes](https://www.naturalearthdata.com/downloads/10m-physical-vectors/) are public domain. The game preserves some ridge peaks and enlarges Ulleungdo and Dokdo for landings. Rebuild with handmade-assets/assets/terrain/earth-etopo/v002/pack.py.

## Global terrain

`world-32.bin.gz` replaces the regional grid for gameplay. It combines [NOAA NCEI ETOPO 2022 surface](https://www.ngdc.noaa.gov/mgg/global/relief/ETOPO2022/data/60s/60s_surface_elev_gtif/ETOPO_2022_v1_60s_N90W180_surface.tif) and [Natural Earth land and lakes](https://www.naturalearthdata.com/downloads/10m-physical-vectors/). The 11,520 by 5,761 byte grid starts at 180° W, 90° S and advances east then north at 1/32° intervals. Longitude wraps. Values through 47 represent fractional land cover divided by 47. Values from 48 represent inland elevation in metres as ((code - 48) / 2.2) squared. The game retains the global depth grid for bathymetry. Ulleungdo, Dokdo and the existing Maldives and Tuvalu landing areas have minimum playable sizes. Rebuild with handmade-assets/assets/terrain/earth-etopo/v003/pack.py.
