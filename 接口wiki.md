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
`
{status:1,msg:"恭喜注册成功"}
`
##### 注册失败
`
{status:0,msg:"注册失败"}
`
### 获取当前用户登记的版权列表
#### url：`/user/getCopyRightsByUser`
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
`

`

