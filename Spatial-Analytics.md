# Spatial Analytics using pgGeocoder with GeoFuse

Combining pgGeocoder with [GeoFuse](https://github.com/mbasa/geofuse), it is possible to use the tabular output of the geocoder and create thematic maps for `Spatial Analytics` and provide more insights to assist in decision making.

This wiki uses `pgAdmin4` to query and display PostgreSQL's data.


### Tabular Data

It is quite common to view tabular data with addresses and metric attributes such the one below. This example data can be a table of convenience stores with their addresses and last month's sale along with this month's sales. The problem here is that it is very difficult to determine which areas are doing well and which areas where the sales are declining by just going through the table, and there is a need to view the data spatially in order to do any form of analytics. 


<img width="1158" alt="Screenshot 2024-01-29 at 15 22 52" src="https://github.com/mbasa/pgGeocoder/assets/462884/07b8e990-a9c3-4124-8773-5eb31a52cd72">


### pgGeocoder

To view this data spatially, geometric information has to be added. And this is done by geocoding the addresses and get its longitude and latitude so that it can be viewed in a map. Using `pgGeocoder`, the geocoding process can be done in place, since calling the geocoder function is very much like calling any other PostgreSQL function. In order for pgGeocoder to geocode the addresses, the following has to be done:

* Add a special column type that will contain the geocoder results.

```sql
ALTER TABLE tokyo_demo ADD COLUMN gc geores;
```

* Populate the created column by calling pgGeocoder's `geocoder` function in a SQL UPDATE statement. 

```sql
UPDATE tokyo_demo SET gc = geocoder( address );
```
  
**Note:** The demo table contains 40,578 records, and it took `61 seconds` for pgGeocoder to geocode the addresses with a MacBook Pro M1 machine. 

### GeoFuse

After geocoding the addresses with pgGeocoder, the table now contains both the `normalized` information of the address and, most importantly, the geographic longitude and latitude data. With this, it is now possible to use `GeoFuse` to view the data in a thematic map.

GeoFuse is able to draw points if the table passed to it contains **lon and lat** fields that will hold the coordinates of the record. So for this, the geocoder resulting coordinates stored in the `gc` column will be used  with the SQL statement below: 

```sql
select address,
last_sales::int  as 先月売上,
this_sales::int  as 今月売上,
(gc).x as lon,
(gc).y as lat 
from tokyo_demo;
```

The resulting data that can be seen pgAdmin now can be *Copy* and then *Pasted* into GeoFuse. Do ensure though that the `Copy With Header` is checked when doing the Copy and Paste in the pgAdmin console option.  


<img width="1158" alt="Screenshot 2024-01-29 at 15 34 32" src="https://github.com/mbasa/pgGeocoder/assets/462884/7062a1ea-8f49-401c-a928-22e35e1f0f8d">


Once Copied, the data can be now Pasted into the GeoFuse web application page. Add a Layer Name, and then press Submit to send the data into the GeoFuse server.


<img width="1175" alt="Screenshot 2024-01-29 at 15 36 11" src="https://github.com/mbasa/pgGeocoder/assets/462884/70894598-9aba-4ace-a9d2-7bafd601a1e1">

By clicking the the `Display Map` button once the data has been submitted, a new Tab Page will be created showing a map with the 40,578 points that have been created. 

<img width="1175" alt="Screenshot 2024-01-29 at 15 36 46" src="https://github.com/mbasa/pgGeocoder/assets/462884/66b6d7d2-8f41-45cd-8d9d-ad3a1c58d2d6">

The data can now be zoomed into and queried. 

<img width="1175" alt="Screenshot 2024-01-29 at 15 38 42" src="https://github.com/mbasa/pgGeocoder/assets/462884/ea27b73a-f530-454d-929f-40bd48076f1e">

