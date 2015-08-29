# 推送

### 推送热门商品
`触发时间` 每个整点

```
计算当地时间为早上 9点（可配置）的时区、国家
通过 user.countryRef 获取位于该时区国家的用户
对于国家为中国的用户
  调用 RecommendationService.recommendItems 为用户推荐商品
  向用户推送 recommend/dailyInChina
对于国家为国外的用户
  调用 RecommendationService.recommendItemsInForeignCountry 为用户推荐商品
  向用户推送 recommend/dailyInForeignCountry
```

# 交易处理

### 自动确认收货
`触发时间` 每个整点

```
查找状态为 已发货，且发货时间为 14 天（可配置）前的交易
调用 TradeService.statusTo 更新状态至 自动收货
```

### 自动撤单
`触发时间` 每个整点

```
查找状态为 请求收货中，且发货时间为 7 天（可配置）前的交易
调用 TradeService.statusTo 更新状态至 自动收货
```

# 数据备份

### 备份融云纪录
`触发时间` 每天 凌晨 1 点

```
调用融云备份接口，备份最近 3 天聊天记录
```