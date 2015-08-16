### trade.status
Key|Code|语义|statusOrder|买方显示|买方操作|卖方显示|卖方操作
---|---|---|---|---|---|---|---
trade.status|0|未接单|a0|未接单|撤单|N/A|N/A
trade.status|1|已接单|b0|已被接单|撤单、投诉|已抢单|发货、取消抢单、投诉
trade.status|2|已发货|b0|已发货|查看物流、确认收货、投诉|已发货|编辑发货信息、投诉
trade.status|3|已确认收货|c0|已完成|---|已完成|---
trade.status|4|已自动确认收货|c0|已完成|---|已完成|---
trade.status|5|请求撤单中|b0|请求撤单中|投诉|买家要求撤单|取消抢单、投诉
trade.status|6|已撤单|c0|已撤单|---|N/A|N/A
trade.status|7|自动撤单|c0|已撤单|---|N/A|N/A
trade.status|8|投诉处理中|c0|投诉处理中|查看投诉|投诉处理中|查看投诉
trade.status|9|投诉处理完成|c0|已完成|查看投诉|已完成|查看投诉
