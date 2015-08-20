### GeoService

```javascript
/**
 * 通过 Google reverseGeocoding api 查询地理位置。
 * 和 db.countries 进行比对后返回。
 * 
 * @param {Object} location
 *      {String} location.lat
 *      {String} location.lng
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

### SearchBuildService

```javascript
SearchBuildService.enableSearch = function(item) {
    // SearchBuildService.rebuildName
    // SearchBuildService.rebuildCountry
    // SearchBuildService.rebuildBrand
    // SearchBuildService.rebuildCategory
};

SearchBuildService.rebuildName = function(item) {
    // SearchBuildService._syncWords
};

SearchBuildService.rebuildCountry = function(item) {
    // SearchBuildService._syncWords
};

SearchBuildService.rebuildBrand = function(item) {
    // SearchBuildService._syncWords
};

SearchBuildService.rebuildCategory = function(item) {
    // SearchBuildService._syncWords
};

SearchBuildService._syncWords = function(type, decreasedWords, decreasedWeight, increasedWords, increasedWeight) {
};

SearchBuildService.recalculateWeight = function(item) {
    // SearchBuildService._syncWeright
};

SearchBuildService._syncWeight = function(type, words, weight) {
};
```

### SearchBuildService

```javascript
SearchTrendService.query = function(pageNo, pageSize, callback) {
};

/**
 * 查询 db.items，按照 weight 倒叙
 * 
 * @param {Int} pageNo
 * @param {Int} pageSize
 * 
 * @param callback function(err, items)
 *      {Array<db.item>} items
 *      
 */
SearchTrendService.queryItems = function(pageNo, pageSize, callback) {
};

/**
 * 查询 db.words 中 type 为品牌的数据，按照 weight 倒叙
 * populate TBD
 * 
 * @param {Int} pageNo
 * @param {Int} pageSize
 * 
 * @param callback function(err, brands)
 *      {Array<db.brand>} brands
 *      
 */
SearchTrendService.queryBrands = function(pageNo, pageSize, callback) {
};

SearchTrendService.queryCounties = function(pageNo, pageSize, callback) {
};

SearchTrendService.queryCategories = function(pageNo, pageSize, callback) {
};

SearchTrendService.queryItemsByCountry = function(_id, pageNo, pageSize, callback) {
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