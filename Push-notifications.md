### 通用
* extras
  * {string} command

### recommend/dailyInChina
* `消息内容` TBD
* `响应页面` U02-User_recommend

### recommend/dailyInForeignCountry
* `消息内容` TBD
* `响应页面` U02-User_recommend

### recommend/gotoForeignCountry
* `消息内容` TBD
* `响应页面` U02-User_recommend

### trade/*
* extras
  * {db.trade._id} _id

### trade/requestCancel
* `消息内容` TBD
* `响应页面` U02-User_seller

### trade/receipted
* `消息内容` TBD
* `响应页面` U02-User_seller

### trade/assigned
* `消息内容` TBD
* `响应页面` U02-User_buyer

### trade/unassigned
* `消息内容` TBD
* `响应页面` U02-User_seller

### trade/delivered
* `消息内容` TBD
* `响应页面` U02-User_buyer

### trade/complaint
* `消息内容` TBD
* `响应页面` U02-User_buyer 或 U02-User_seller

### trade/complaintResolved
* `消息内容` TBD
* `响应页面` U02-User_buyer 或 U02-User_seller
