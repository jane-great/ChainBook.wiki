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
##### 失败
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

