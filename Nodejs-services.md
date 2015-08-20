### GeoService

```javascript
/**
 * 通过 Google reverseGeocoding api 查询地理位置。
 * 和 db.countries 进行比对后返回。
 * 
 * @param {Object} location
 *      {string} location.lat
 *      {string} location.lng
 * 
 * @param callback function(err, country)
 *      country, entity in db.countries
 */
GeoService.reverseGeocoding = function(location, callback) {
};


/**
 * 通过经纬度比对距离差。
 * 如果距离差比较小直接返回 false；
 * 如果距离差比较大则通过 GeoService.reverseGeocoding 比对国家信息。
 * 
 * @param {Object} location1
 * @param {db.country} country1
 * @param {Object} location2
 * 
 * @param callback function(err, differentCountries)
 *      {boolean} differentCountries
 *      
 */
GeoService.differentCountries = function(location1, country1, location2, callback) {
};
```

### SearchService

```javascript
SearchService.enableSearch = function(item) {
    // SearchService.rebuildName
    // SearchService.rebuildCountry
    // SearchService.rebuildBrand
    // SearchService.rebuildCategory
};

SearchService.rebuildName = function(item) {
    // SearchService._syncWords
};

SearchService.rebuildCountry = function(item) {
    // SearchService._syncWords
};

SearchService.rebuildBrand = function(item) {
    // SearchService._syncWords
};

SearchService.rebuildCategory = function(item) {
    // SearchService._syncWords
};

SearchService._syncWords = function(type, decreasedWords, decreasedWeight, increasedWords, increasedWeight) {
};

SearchService.recalculateWeight = function(item) {
    // SearchService._syncWeright
};

SearchService._syncWeright = function(type, words, weight) {
};
```

### PaymentService

```javascript
PaymentService.getPrepayId = function(trade, callback) {
};

PaymentService.syncStatus = function(trade, callback) {
};

PaymentService.reverseSyncDelivery = function(trade, callback) {
};

/**
 * 退款，将钱从平台账户转至买家账户。不会修改交易本身
 * 
 * @param {db.trade} trade
 * @param {function} callback
 *      function(err)
 */
PaymentService.refund = function(trade, callback) {
};

/**
 * 支付，将钱从平台账户转至卖家账户。不会修改交易本身
 * 
 * @param {db.trade} trade
 * @param {function} callback
 *      function(err)
 */
PaymentService.pay = function(trade, callback) {
};
```