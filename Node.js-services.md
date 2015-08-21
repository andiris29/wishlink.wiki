### GeoService

```javascript
/**
 * 通过 Google reverseGeocoding api 查询地理位置。
 * 和 db.countries 进行比对后返回。
 * 
 * @param {object} location
 * @param {number} location.lat
 * @param {number} location.lng
 * @param {reverseGeocoding~callback} callback
 */
/**
 * @callback reverseGeocoding~callback
 * @param {string} err
 * @param {db.countries} country
 */
GeoService.reverseGeocoding = function(location, callback) {
};

/**
 * 通过经纬度比对距离差。
 * 如果距离差比较大则通过 GeoService.reverseGeocoding 比对国家信息，
 * 如果获得到国家信息和 country1 不同，则新国家作为 country2 返回，
 * 其他情况返回 null。
 * 
 * @param {object} location1
 * @param {db.country} country1
 * @param {object} location2
 * @param {differentCountries~callback} callback
 */
/**
 * @callback differentCountries~callback
 * @param {string} err
 * @param {db.country} country2
 */
GeoService.differentCountries = function(location1, country1, location2, callback) {
};
```

### SearchBuildService

```javascript
/**
 * 并发调用 
 * 		rebuildName 以获得 nameWords
 * 		rebuildCountry 以获得 countryRef, countryWords
 * 		rebuildBrand 以获得 brandRef, brandWords
 * 		rebuildCategory 以获得 categoryRef, categoryWords
 * 
 * @param {db.item} item
 * @param {enableSearch~callback} callback
 */
/**
 * @callback enableSearch~callback
 * @param {string} err
 * @param {db.item} item
 */
SearchBuildService.enableSearch = function(item, callback) {
};

/**
 * 访问分词服务器获得 item.name 的分词，保存到 item.nameWords
 * 通过 _syncWords 将分词结果同步到 db.words
 * 
 * @param {db.item} item
 * @param {rebuildName~callback} callback
 */
/**
 * @callback rebuildName~callback
 * @param {string} err
 * @param {db.item} item
 */
SearchBuildService.rebuildName = function(item, callback) {
};

/**
 * 通过全文检索查询 db.counties 中 words 字段，以获得 country
 * 		如果查询失败则创建一个新的 country
 * 保存 item.countryRef, item.countryWords
 * 通过 _syncWords 将分词结果同步到 db.words
 * 
 * @param {db.item} item
 * @param {rebuildCountry~callback} callback
 */
/**
 * @callback rebuildCountry~callback
 * @param {string} err
 * @param {db.item} item
 */
SearchBuildService.rebuildCountry = function(item, callback) {
};

/** 
 * 类似 SearchBuildService.rebuildCountry
 */
SearchBuildService.rebuildBrand = function(item, callback) {
};

/**
 * 查询 db.categories 以获得 category，
 * 		如果查询失败则创建一个新的 category
 * 查询每一级 category.parentRef
 * 保存 item.categoryRef, 并将 category.name 以及所有 parentRef.name 保存为 item.categoryWords
 * 通过 _syncWords 将分词结果同步到 db.words
 * 
 * @param {db.item} item
 * @param {rebuildCategory~callback} callback
 */
/**
 * @callback rebuildCategory~callback
 * @param {string} err
 * @param {db.item} item
 */
SearchBuildService.rebuildCategory = function(item, callback) {
};

/**
 * 查询 item 所对应的 trades 的数量，作为 A
 * 查询 item 所对应的交易成功的 trades 的数量，作为 B
 * weight = A * 1 + B * 4
 * 通过 _syncWeight 将计算结果同步到 db.words 中
 * 
 * @param {db.item} item
 * @param {recalculateWeight~callback} callback
 */
/**
 * @callback recalculateWeight~callback
 * @param {string} err
 * @param {db.item} item
 */
SearchBuildService.recalculateWeight = function(item, callback) {
};

/**
 * 比较 fromWords 和 toWords 以找出减少／增加的 word
 * 调整 db.words 中相应数据的 weight
 * 
 * @param {code} type
 * @param {string[]} fromWords
 * @param {string[]} toWords
 * @param {int} weight
 * @param {_syncWords~callback} callback
 */
/**
 * @callback _syncWords~callback
 * @param {string} err
 */
SearchBuildService._syncWords = function(type, fromWords, toWords, weight, callback) {
};

/**
 * 比较 fromWords 和 toWords 以找出减少／增加的 word
 * 调整 db.words 中相应数据的 weight
 * 
 * @param {code} type
 * @param {string[]} words
 * @param {int} fromWeight
 * @param {int} toWeight
 * @param {_syncWeight~callback} callback
 */
/**
 * @callback _syncWeight~callback
 * @param {string} err
 */
SearchBuildService._syncWeight = function(type, words, fromWeight, toWeight) {
};
```

### SearchTrendService

```javascript
SearchTrendService.query = function(pageNo, pageSize, callback) {
};

/**
 * 查询 db.items，按照 weight 倒叙
 * 
 * @param {int} pageNo
 * @param {int} pageSize
 * @param {queryItems~callback} callback
 */
/**
 * @callback queryItems~callback
 * @param {string} err
 * @param {db.item[]} items
 */
SearchTrendService.queryItems = function(pageNo, pageSize, callback) {
};

/**
 * 类似 SearchTrendService.queryItems
 */
SearchTrendService.queryItemsByCountry = function(_id, pageNo, pageSize, callback) {
};

/** 
 * 查询 db.words 中 type 为国家的数据，根据 ref 做数据聚集，按照 weight 倒叙
 * Populate ref
 * 
 * @param {int} pageNo
 * @param {int} pageSize
 * @param {queryCounties~callback} callback
 */
/**
 * @callback queryCounties~callback
 * @param {string} err
 * @param {db.county[]} countries
 */
SearchTrendService.queryCounties = function(pageNo, pageSize, callback) {
};

/** 
 * 类似 SearchTrendService.queryCounties  
 */
SearchTrendService.queryBrands = function(pageNo, pageSize, callback) {
};

/** 
 * 类似 SearchTrendService.queryBrands  
 */
SearchTrendService.queryCategories = function(pageNo, pageSize, callback) {
};
```

### PaymentService

```javascript
/** 
 * 参考倾秀
 */
PaymentService.getPrepayId = function(trade, callback) {
};

/** 
 * 参考倾秀
 */
PaymentService.syncStatus = function(trade, callback) {
};

/** 
 * 参考倾秀
 */
PaymentService.reverseSyncDelivery = function(trade, callback) {
};

/**
 * 退款，将钱从平台账户转至买家账户。不会修改交易本身
 * 
 * @param {db.trade} trade
 * @param {refund~callback} callback
 */
/**
 * @callback refund~callback
 * @param {string} err
 */
PaymentService.refund = function(trade, callback) {
};

/**
 * 支付，将钱从平台账户转至卖家账户。不会修改交易本身
 * 
 * @param {db.trade} trade
 * @param {pay~callback} callback
 */
/**
 * @callback pay~callback
 * @param {string} err
 */
PaymentService.pay = function(trade, callback) {
};
```

### NotificationService TBD

```javascript
```