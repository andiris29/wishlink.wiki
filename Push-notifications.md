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
* `消息内容` 恭喜哟！你发布的心愿审核通过了
* `响应页面` U02-User_buyer

### trade/itemDisapproved
* `消息内容` 你发布的心愿还需要完善，现在就去吧
* `响应页面` U02-User_buyer

### trade/assigned
* `消息内容` 你的心愿已经被接单了，请耐心等待哦
* `响应页面` U02-User_buyer

### trade/unassigned（主动撤单）
* `消息内容` 你确定要撤单吗？
* `响应页面` U02-User_buyer

### trade/unassigned2（卖家撤单）
* `消息内容` 已被接单的订单需要卖家同意才能撤销哦
* `响应页面` U02-User_buyer

### trade/delivered
* `消息内容` 你的心愿快要达成了，正马不停蹄朝你飞来
* `响应页面` U02-User_buyer

### trade/requestCancel（主动撤单）
* `消息内容` 您取消了抢单，买家会伤心的，确定要取消吗？
* `响应页面` U02-User_seller

### trade/requestCancel（买家提出撤单）
* `消息内容` 买家请求撤单，请帮助买家取消此订单，谢谢
* `响应页面` U02-User_seller

### trade/receipted
* `消息内容` 撤单成功
* `响应页面` U02-User_seller

### trade/complaint
* `消息内容` 您的投诉我们很在乎，会尽快处理哦
* `响应页面` U02-User_buyer 或 U02-User_seller

### trade/complaintResolved
* `消息内容` 您的投诉已解决，请查看
* `响应页面` U02-User_buyer 或 U02-User_seller