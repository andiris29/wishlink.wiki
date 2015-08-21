# 应用服务器 Nodejs

### 通用
* $支持翻页
```javascript
/**
 * @param {Number} [req.pageNo=1] 页号，起始为 1
 * @param {Number} [req.pageSize=10] 每页数量
 * 
 * @return {String} res
 *       {Int} metadata.numPages 总页数
 *       {Int} metadata.numTotal 总数量
 */
```

### 地理位置
* geo/trace
```javascript
/**
 * Get
 * $支持翻页
 * 
 * $登录验证
 * 
 * @validator login
 * @tag paging
 * 
 * @param {Number} req.location.lat
 * @param {Number} req.location.lng
 * 
 * @return {String} res
 *       metadata
 *       data
 */
```
