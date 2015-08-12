# Text indexes
MongoDB 提供的全文搜索支持

* Pros
  * 实现成本低，MongoDB 原生支持

* Cons
  * 不支持中文自动分词，需要添加辅助分词字段

### Example
### db.orders
	/* 1 */
	{
	    "_id" : ObjectId("55bc4695860e215d01b18937"),
	    "name" : "美国代购正品af情侣短袖t恤女男夏装潮纯棉休闲修身打底衫半袖",
	    "brand" : "AF",
	    "price" : 99,
	    "nameTags" : "美国 代购 正品 af 情侣 短袖 t恤 女 男 夏装 潮 纯棉 休闲 修身 打底衫 半袖"
	}

	/* 2 */
	{
	    "_id" : ObjectId("55bcc43e976d6700ce95c318"),
	    "name" : "日本代购正品af情侣短袖t恤女男夏装潮纯棉休闲修身打底衫半袖",
	    "brand" : "AF",
	    "price" : 99,
	    "nameTags" : "日本 代购 正品 af 情侣 短袖 t恤 女 男 夏装 潮 纯棉 休闲 修身 打底衫 半袖"
	}

### text index
    { nameTags: "text" }

### aggregate
    db.orders.aggregate(
       [
         { $match: { $text: { $search: "日本 正品" } } },
         { $sort: { score: { $meta: "textScore" } } },
         { $skip : 0 },
         { $limit : 10 }
       ]
    )

### results
    /* 1 */
    {
        "result" : [ 
            {
                "_id" : ObjectId("55bcc43e976d6700ce95c318"),
                "name" : "日本代购正品af情侣短袖t恤女男夏装潮纯棉休闲修身打底衫半袖",
                "brand" : "AF",
                "price" : 99,
                "nameTags" : "日本 代购 正品 af 情侣 短袖 t恤 女 男 夏装 潮 纯棉 休闲 修身 打底衫 半袖"
            }, 
            {
                "_id" : ObjectId("55bc4695860e215d01b18937"),
                "name" : "美国代购正品af情侣短袖t恤女男夏装潮纯棉休闲修身打底衫半袖",
                "brand" : "AF",
                "price" : 99,
                "nameTags" : "美国 代购 正品 af 情侣 短袖 t恤 女 男 夏装 潮 纯棉 休闲 修身 打底衫 半袖"
            }
        ],
        "ok" : 1.0000000000000000
    }

# Elastic Search
基于 Apache Lucene 的第三方搜索引擎实现。

* Pros
  * 能够发挥 Lucene 的强大搜索功能

* Cons
  * 部署复杂
  * 需要借助 Mongo Connector 同步数据库与搜索引擎

### References
* [结巴分词](https://github.com/fxsjy/jieba)
* [Text Indexes](http://docs.mongodb.org/manual/core/index-text/)
* [MongoDB Blog: How to Perform Fuzzy-Matching with Mongo Connector and Elastic Search](http://blog.mongodb.org/post/95839709598/how-to-perform-fuzzy-matching-with-mongo-connector)