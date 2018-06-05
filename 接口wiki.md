> **项目baseUrl：**`http://localhost:3000/ChainBook`
## 用户类接口
### 登录
#### url：`/user/localLogin`
#### method：`POST`
#### 是否需要登录态：否
#### 入参
| 参数 | 类型 | 是否必填  | 示例 | 备注 |
|------| ---- | ---- | ---- | ---- |
| userName | String | 是 | admin | 用户名 |
| pwd | String | 是 | 123 | 密码 |
#### 返回结果
##### 成功
```
{
    "status": 1,
    "msg": "login success"
}
```
### 注销
#### url：`/user/localLogout`
#### method：`POST`
#### 是否需要登录态：是
#### 入参：无
#### 返回结果
##### 未登录
```
{
    "status": 10000,
    "msg": "请先登录"
}
```
##### 注销成功
```
{
    "status": 1,
    "msg": "success"
}
```
### 注册
#### url：`/user/register`
#### method：`POST`
#### 是否需要登录态：否
#### 入参
| 参数 | 类型 | 是否必填  | 示例 | 备注 |
|------| ---- | ---- | ---- | ---- |
| userName | String | 是 | admin | 用户名 |
| pwd | String | 是 | 123 | 密码 |
| email | String | 是 | test@qq.com | 邮箱 |
| mobile | String | 是 | 1231234567 | 手机号 |
#### 返回结果
##### 注册成功
```
{
    "status": 1,
    "msg": "恭喜注册成功"
}
```
##### 注册失败
```
{
    "status": 0,
    "msg": "注册失败"
}
```
### 获取当前用户登记的版权列表
#### url：`/user/getCopyRightsByUser`
#### method：`GET`
#### 是否需要登录态：是
#### 入参：无
#### 返回结果
##### 未登录
```
{
    "status": 10000,
    "msg": "请先登录"
}
```
##### 正常
```
{
    "status": 1,
    "msg": "success",
    "data": [
        {
            "_id": "5b0e778305373eafe9ceed5f",
            "copyright": [
                {
                    "copyrightId": "5b0e792605373eafe9ceed61",
                    "workName": "链书设计大全",
                    "resourcesIpfsHash": "0x7cF2baAe306B1B0476843De3909097be0E6850f3",
                    "resourcesIpfsDHash": "0x7cF2baAe306B1B0476843De3909097be0E6850f3",
                    "localUrl": "http://localhost:3000/ChainBook/login?userName=admin&pwd=admin",
                    "copyrightAddress": "版权合约的地址",
                    "resourcesAddress": "资源合约地址"
                }
            ]
        }
    ]
}
```
### 获取当前用户购买资源列表
#### url：`/user/getPurchasedResourcesByUser`
#### method：`GET`
#### 是否需要登录态：是
#### 入参：无
#### 返回结果
##### 未登录
```
{
    "status": 10000,
    "msg": "请先登录"
}
```
##### 正常
```
{
    "status": 1,
    "msg": "success",
    "data": [
        {
            "_id": "5b0e778305373eafe9ceed5f",
            "purchasedResources": [
                {
                    "resourceId": "5b0f597905373eafe9ceed62",
                    "resourceName": "以太坊白皮书",
                    "type": "book",
                    "tokenId": "book_contracts_token_id",
                    "sellStatus": 1,
                    "sellPrice": "20.00",
                    "rentOutStatus": 0,
                    "rentPrice": "2.00"
                }
            ]
        }
    ]
}
```
### 获取当前用户租赁资源列表
#### url：`/user/getRentResourcesByUser`
#### method：`GET`
#### 是否需要登录态：是
#### 入参：无
#### 返回结果
##### 未登录
`
{
    "status": 0,
    "msg": "请先登录"
}
`
##### 正常
```
{
    "status": 1,
    "msg": "success",
    "data": [
        {
            "_id": "5b0e778305373eafe9ceed5f",
            "rentResources": [
                {
                    "resourceId": "5b0f597905373eafe9ceed62",
                    "resourceName": "以太坊白皮书",
                    "type": "book",
                    "tokenId": "book_contracts_token_id",
                    "rentTime": 30
                }
            ]
        }
    ]
}
```
### 出售当前的已购买的图书
#### url：`/user/purchasedResources/sell`
#### method：`POST`
#### 是否需要登录态：是
#### 入参
| 参数 | 类型 | 是否必填  | 示例 | 备注 |
|------| ---- | ---- | ---- | ---- |
| tokenId | String | 是 |  | 拥有图书的tokenId |
| sellPrice | String | 是 | 20.00 | 出售图书的价格 |
#### 返回结果
##### 未登录
```
{
    "status": 10000,
    "msg": "请先登录"
}
```
##### 正常
```
{
    "status": 1,
    "msg": "挂出售卖成功"
}
```
##### 失败
```
{
    "status": 0,
    "msg": "挂出售卖失败"
}
```
### 租赁当前的已购买的图书
#### url：`/user/purchasedResource/rentOut`
#### method：`POST`
#### 是否需要登录态：是
#### 入参
| 参数 | 类型 | 是否必填  | 示例 | 备注 |
|------| ---- | ---- | ---- | ---- |
| tokenId | String | 是 |  | 拥有图书的tokenId |
| rentPrice | String | 是 | 20.00 | 出租图书的价格 |
#### 返回结果
##### 未登录
```
{
    "status": 10000,
    "msg": "请先登录"
}
```
##### 正常
```
{
    "status": 1,
    "msg": "挂出出租成功"
}
```
##### 失败
```
{
    "status": 0,
    "msg": "挂出出租失败"
}
```
## 版权信息类
### 获取资源版权信息详情
#### url：`/copyright/getResourceCopyrightDetailById`
#### method：`GET`
#### 是否需要登录态：否
#### 入参
| 参数 | 类型 | 是否必填  | 示例 | 备注 |
|------| ---- | ---- | ---- | ---- |
| id | String | 是 | 5b0e792605373eafe9ceed61 | 版权资源的id |
#### 返回结果
##### 失败
```
{
    "status": 0,
    "msg": "get resource copyright detail fail."
}
```
##### 成功
```
{
    "status": 1,
    "msg": "success",
    "data": {
        "rights": [
            "发表权",
            "修改权",
            "出租权"
        ],
        "createDate": "2018-06-05T13:15:39.318Z",
        "updateDate": "2018-06-05T13:15:39.318Z",
        "_id": "5b0e792605373eafe9ceed61",
        "workName": "链书设计大全",
        "workCategory": "word",
        "copyrightAddress": "版权合约的地址",
        "resourceAddress": "资源合约的地址",
        "resourceHash": "",
        "resourceDHash": "",
        "localUrl": "",
        "account": "",
        "author": [
            {
                "authorName": "eth",
                "identityNum": "430080989080809801x"
            }
        ],
        "workProperty": "原创",
        "belong": "合作作品",
        "auditStatus": 1,
        "publishStatus": 1
    }
}
```
### 申请资源版权信息详情
#### url：`/copyright/apply`
#### method：`POST`
#### 是否需要登录态：是
#### 入参
| 参数 | 类型 | 是否必填  | 示例 | 备注 |
|------| ---- | ---- | ---- | ---- |
| workName | String | 是 | 链书设计大全 | 版权名称 |
| workCategory | String | 是 | 文字 | 版权类别,可选值:`文字`、`口述` ...|
| localUrl | String | 是 | "local/file/sample-xv20s51528202601031.doc" | 上传样本的url |
| authors | JSONArray | 是 | `[{authorName:"某某",identityType:"身份证",identityNum: "430080989080809801x"}]` | 作者信息,身份类别,可选值:`身份证`、`护照` ...|
| workProperty | String | 是 | 原创 | 著作属性，可选值:`原创`、`翻译` |
| rights | String | 是 | `["发表权", "修改权","出租权" ]` | 版权资源的id |
| belong | String | 是 | 合作作品 | 所属类别,可选值:`合作作品`、`护照` |
#### 返回结果
##### 失败
```
{
    "status": 0,
    "msg": "get resource copyright detail fail."
}
```
##### 成功
