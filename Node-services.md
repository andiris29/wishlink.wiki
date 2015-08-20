### GeoService

```javascript
/**
 * @param location plainobject
 *      location.lat string
 *      location.lng string
 * 
 * @param callback function(err, country)
 *      country, entity in db.countries
 */
GeoService.reverseGeocoding = function(location, callback) {
};


/**
 * @param location1 plainobject
 *      location1.lat string
 *      location1.lng string
 * 
 * @param country1 entity in db.countries
 * 
 * @param location2 plainobject
 *      location2.lat string
 *      location2.lng string
 * 
 * @param callback function(err, differentCountries)
 *      differentCountries boolean
 *      
 */
GeoService.differentCountries = function(location1, country1, location2, callback) {
};

```