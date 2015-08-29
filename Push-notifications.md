### 通用
* extras
  * {string} command 即是该 wiki 每条推送标题

# 推荐

### recommend/dailyInChina
* `消息内容` TBD
* `响应页面` U02-User_recommend

### recommend/dailyInForeignCountry
* `消息内容` TBD
* `响应页面` U02-User_recommend

### recommend/gotoForeignCountry
* `消息内容` TBD
* `响应页面` U02-User_recommend

# 交易

### trade/*
* extras
  * {db.trade._id} _id

### trade/itemApproved
* `消息内容` TBD
* `响应页面` U02-User_buyer

### trade/itemDisapproved
* `消息内容` TBD
* `响应页面` U02-User_buyer

### trade/assigned
* `消息内容` TBD
* `响应页面` U02-User_buyer

### trade/unassigned
* `消息内容` TBD
* `响应页面` U02-User_buyer

### trade/delivered
* `消息内容` TBD
* `响应页面` U02-User_buyer

### trade/requestCancel
* `消息内容` TBD
* `响应页面` U02-User_seller

### trade/receipted
* `消息内容` TBD
* `响应页面` U02-User_seller

### trade/complaint
* `消息内容` TBD
* `响应页面` U02-User_buyer 或 U02-User_seller

### trade/complaintResolved
* `消息内容` TBD
* `响应页面` U02-User_buyer 或 U02-User_seller
