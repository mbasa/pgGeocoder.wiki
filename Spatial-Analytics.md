# Spatial Analytics using pgGeocoder with GeoFuse

Combining pgGeocoder with [GeoFuse](https://github.com/mbasa/geofuse), it is possible to use the tabular output of the geocoder and create thematic maps for `Spatial Analytics` to provide more insights to assist in decision making.

This wiki uses `pgAdmin 4` to query and display PostgreSQL's data.


### Tabular Data

It is quite common to view tabular data with addresses and metric attributes such the one below. This example data can be a table of convenience stores with their addresses and last month's sale along with this month's sales. The problem here is that it is very difficult to determine which areas are doing well and which areas where the sales are declining by just going through the table 


<img width="1158" alt="Screenshot 2024-01-29 at 15 22 52" src="https://github.com/mbasa/pgGeocoder/assets/462884/07b8e990-a9c3-4124-8773-5eb31a52cd72">



