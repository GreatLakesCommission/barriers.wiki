## Upstream Cache

Two places:

1. Redis cache (EPSG: 3857) in WKT format for regular upstreams;
2. Shape file (EPSG: 3857) for extremely large upstream features served through WMS;

Once the shp file is imported. gid and objectid columns should be removed. Then alter barrierid to gid. This field contains the unique identifier for each upstream segments collection. Failing to do so will break extreme-large-upstream display!

Current Redis cache input: UpstreamWKT12_09.txt

Current upstream shp file: upstreams1209.shp

