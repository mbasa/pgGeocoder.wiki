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

From here, the `gc` column should now contain the geocoded data of the address.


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

### Aggregating Data for Better Visualization

Looking at the point data just created though, it is still quite difficult to extract any insights from the map. GeoFuse can match Shikuchoson (市区町村名) name with a map polygon geometric object as long as the data passed has a `shikuchoson_name` column, then do thematics on that resulting map. This might provide a much better understanding of the data instead of just viewing the points. 

To do this, the table data will be `aggregated` by shikuchosn normalized data created by the geocoder, by using the SQL GROUP BY functionality. The metric attributes can summed up using the SUM() function, although other statistical functions supported by the PostgreSQL database can be used. The SQL statement will be: 

```sql
select (gc).todofuken||(gc).shikuchoson as shikuchoson_name,
sum(last_sales)::int as 先月売上,
sum(this_sales)::int as 今月売上
from tokyo_demo
group by (gc).todofuken,(gc).shikuchoson;
```

<img width="1158" alt="Screenshot 2024-01-29 at 16 23 59" src="https://github.com/mbasa/pgGeocoder/assets/462884/a3e355c6-ce7e-4b28-bd02-4fe8d2f6ec80">

The table data can then be **Copied** and **Pasted** once more into GeoFuse, and the resulting map with thematics will be:

<img width="1175" alt="Screenshot 2024-01-29 at 16 26 46" src="https://github.com/mbasa/pgGeocoder/assets/462884/2d5843fb-0723-4e28-aa97-b15157983ea1">


This demo just uses sample data, but by just looking at the created thematics map, it is easy now to conclude where sales are doing well and area where sales are not doing as well. 

### Drill Down

The concept of Drilling Down is to go from an overview into a more detailed view which will provide more information. In GeoFuse' case, it is possible go from the Shikuchoson level into an Ooaza (or Choume) level since GeoFuse can also match an Ooaza level address with a polygon geometric object as long as there is an `ooaza_name` column in the passed data, and then again do thematics on the resulting map.  The Ooaza data of the address is also provided by the geocoder, and can be similarly used to aggregate data with the SQL GROUP BY function. In this example, we will drill down into the Suginami-Ku (杉並区) area. 

The SQL statement will be: 

```sql
select (gc).todofuken||(gc).shikuchoson||(gc).ooaza as ooaza_name,
sum(last_sales)::int as 先月売上,
sum(this_sales)::int as 今月売上
from tokyo_demo
where (gc).shikuchoson = '杉並区'
```

<img width="1158" alt="Screenshot 2024-01-29 at 16 30 06" src="https://github.com/mbasa/pgGeocoder/assets/462884/d9b18edf-a1e2-4782-b9ed-0d08610eb1de">

The table data can then be **Copied** and **Pasted** once more into GeoFuse, and the resulting map with thematics will be:

<img width="1175" alt="Screenshot 2024-01-29 at 16 33 05" src="https://github.com/mbasa/pgGeocoder/assets/462884/df71b68e-1d4c-4bea-8882-cd088c763ce4">


### GeoFuse Added Functionalities

Aside from creating Thematic Maps from passed data sets, GeoFuse can also create a Pie Chart to display the data spread count of the thematic numeric categories: 


<img width="1175" alt="Screenshot 2024-01-29 at 16 54 25" src="https://github.com/mbasa/pgGeocoder/assets/462884/459992b6-e797-40df-9257-9eda24dcc06c">


Also, it is also possible to edit the category numeric ranges as well as its colors. 


<img width="1175" alt="Screenshot 2024-01-29 at 16 55 10" src="https://github.com/mbasa/pgGeocoder/assets/462884/ce30c1ee-a964-4ea8-b8d3-655797a8fae8">




