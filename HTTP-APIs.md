# 应用服务器 Nodejs

### 通用

* [all]
```javascript
/**
 * @return {object} res.metadata
 * @return {string} res.metadata.err
 * @return {string} res.metadata.err.code
 * @return {string} res.metadata.err.message
 * @return {object} res.data
 */
```

* [paging]
```javascript
/**
 * @param {int} [req.pageNo=1] 页号，起始为 1
 * @param {int} [req.pageSize=10] 每页数量
 * 
 * @return {int} res.metadata.numPages 总页数
 * @return {int} res.metadata.numTotal 总数量
 */
```

* [loginValidation]
```javascript
/**
 * @return {string} res.metadata.err.code
 * 		ERR_NOT_LOGGED_IN
 */
```

### 地理位置
* geo/trace
```javascript
/**
 * 将地理位置保存到 geoTraces 中
 * A，获取最后一次有 geoTrace.coutryRef 的数据
 * B，调用 GeoService.differentCountries 获取新国家信息
 * 
 * 如果 A 查询失败，或 B 获取到新国家信息成功
 * 		更新当前 geoTrace.countryRef
 * 		如果新国家 country.iso3166 不是 CHN，调用 NotificationService.TBD
 * 
 * @method post
 * 
 * @param {number} req.device
 * @param {number} req.location.lat
 * @param {number} req.location.lng
 */
```

### 用户
* user/loginViaWeixin
```javascript
/**
 * 参考倾秀
 */
```

* user/loginViaWeibo
```javascript
/**
 * 参考倾秀
 */
```

* user/update
```javascript
/**
 * 参考倾秀
 */
```

* user/updatePortrait
```javascript
/**
 * 参考倾秀
 */
```

* user/updateBackground
```javascript
/**
 * 参考倾秀
 */
```

### 搜索
* search/search [paging]
```javascript
/**
 * 调用 SearchTrendService.queryKeywords
 * 
 * @param {string} req.keyword
 * 
 * @return {db.item[]} res.data.items
 */
```

### 搜索建议
* suggestion/any [paging]
```javascript
/**
 * 调用 SearchSuggestionService.queryAny
 * 
 * @param {string} req.keyword
 * 
 * @return {string[]} res.data.keywords
 */
```

* suggestion/name [paging]
```javascript
/**
 * 调用 SearchSuggestionService.queryName
 * 
 * @param {string} req.keyword
 * 
 * @return {string[]} res.data.keywords
 */
```

* suggestion/country [paging]
```javascript
/**
 * 调用 SearchSuggestionService.queryCountry
 * 
 * @param {string} req.keyword
 * 
 * @return {string[]} res.data.keywords
 */
```

* suggestion/brand [paging]
```javascript
/**
 * 调用 SearchSuggestionService.queryBrand
 * 
 * @param {string} req.keyword
 * 
 * @return {string[]} res.data.keywords
 */
```

### 搜索趋势
* trend/keywords
```javascript
/**
 * 调用 SearchTrendService.queryKeywords
 * 
 * @return {object[]} res.data.keywords
 * @return {string} res.data.keywords[].keyword
 * @return {string} res.data.keywords[].weight
 */
```

* trend/country
```javascript
/**
 * TBD
 */
```

* trend/brand
```javascript
/**
 * TBD
 */
```

* trend/category
```javascript
/**
 * TBD
 */
```

### 报表
* report/numTrades
```javascript
/**
 * TBD
 */
```

### 心愿
* wish/publish
```javascript
/**
 * TBD
 */
```

* wish/accept
```javascript
/**
 * TBD
 */
```

* wish/reject
```javascript
/**
 * TBD
 */
```


### 商品查询
* itemFeeding/recommendation
```javascript
/**
 * TBD
 */
```

* itemFeeding/favorite
```javascript
/**
 * TBD
 */
```

### 交易
* trade/prepay
```javascript
/**
 * TBD
 */
```

* trade/payCallback
```javascript
/**
 * TBD
 */
```

* trade/postpay
```javascript
/**
 * TBD
 */
```

* trade/cancel
```javascript
/**
 * TBD
 */
```

* trade/assignToMe
```javascript
/**
 * TBD
 */
```

* trade/unassign
```javascript
/**
 * TBD
 */
```

* trade/deliver
```javascript
/**
 * TBD
 */
```

* trade/receipt
```javascript
/**
 * TBD
 */
```

* trade/submitArbitration
```javascript
/**
 * TBD
 */
```

* trade/award
```javascript
/**
 * TBD
 */
```

### 交易查询
* tradeFeeding/asSeller
```javascript
/**
 * TBD
 */
```

* tradeFeeding/asBuyer
```javascript
/**
 * TBD
 */
```

* tradeFeeding/byItem
```javascript
/**
 * TBD
 */
```

### 数据维护
* maintenance/rebuildCountries
```javascript
/**
 * TBD
 */
```

* maintenance/rebuildBrands
```javascript
/**
 * TBD
 */
```

* maintenance/rebuildCategories
```javascript
/**
 * TBD
 */
```

# 分词服务器 Python
* segmentation/segment
```javascript
/**
 * TBD
 */
```


# 支付服务器 Java
* wechat/prepay
```javascript
/**
 * 参考倾秀
 */
```

* wechat/queryOrder
```javascript
/**
 * 参考倾秀
 */
```

* wechat/deliverNotify
```javascript
/**
 * 参考倾秀
 */
```
