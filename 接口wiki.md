> **项目baseUrl：**`http://localhost:3000/ChainBook`
## 用户类接口
### 登录
#### url：`/user/localLogin`
#### method：`POST`
#### 是否需要登录态：否
#### 入参
| 参数 | 类型 | 示例 | 备注 |
|------| ---- | ---- | ---- |
| userName | String | admin | 用户名 |
| pwd | String | 123 | 密码 |
#### 返回结果
`

`
### 注销
#### url：`/user/localLogout`
#### method：`POST`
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
##### 注销成功
`
{
    "status": 1,
    "msg": "success"
}
`
### 登录
#### url：`/user/localLogin`
#### method：`POST`
#### 是否需要登录态：否
#### 入参
| 参数 | 类型 | 示例 | 备注 |
|------| ---- | ---- | ---- |
| userName | String | admin | 用户名 |
| pwd | String | 123 | 密码 |
#### 返回结果
`

`



