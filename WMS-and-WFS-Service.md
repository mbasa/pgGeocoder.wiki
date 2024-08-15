Creating a WMS/WFS service for pgGeocoder is quite straightforward when using GeoServer and its `Parametric SQL View Layers`. To configure GeoServer to serve both the geocoder and reverse_geocoder functionalities, the following can be done:


## Geocoder

### Setup

* Create a PostgreSQL Store on the database that contains `pgGeocoder` application and its data.

* Create a new Layer, and click on the `Configure new SQL view...` link.

<img width="1157" alt="Screenshot 2024-08-14 at 15 02 48" src="https://github.com/user-attachments/assets/afca1dd5-10bd-460f-89fe-58612e5ede67">

* Set the SQL statement to 

```sql
SELECT todofuken,shikuchoson,ooaza,chiban,go,ST_POINT(x,y,4326) 
 AS geom FROM geocoder( '%address%' )
```
<img width="1148" alt="Screenshot 2024-08-14 at 15 06 11" src="https://github.com/user-attachments/assets/e2549594-0b5b-4f11-aa87-ed626d9441e9">


* Set the SQL view parameters by clicking on the `Guess parameters from SQL` link. The `address` parameter should appear. It is best to set a desired `Validation regular expression`, and for this example  `[^;']+` is set to prevent SQL injection attacks. 

* Set the Attributes list by clicking on the `Refresh` link. The fields `todofuken,shikuchoson,ooaza,chiban,go,geom` should appear.

* Once the SQL View parameters have been set, press `Save` which will bring back the New Layer creation page. 

* From there, set the Bounding Box of the Layer. Since the geocoder returns a 4326 projection, the basic world bounding parameters `-180,-90,180,90` can be used. 

<img width="1148" alt="Screenshot 2024-08-14 at 15 07 22" src="https://github.com/user-attachments/assets/d2a236a0-afd5-4796-a413-429f9a3c026e">

* When the Bounding Box parameters have been set, the new layer can now be saved and used. 

### Usage

Once the layer has been created, it is now possible to dynamically geocode an address and have a map returned in the case of WMS, or have the geocoded address' attributes retured for WFS. This is done by setting a value to the SQL parameter that was previously configured  




## Reverse Geocoder

