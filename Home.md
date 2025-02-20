# 全局公共参数

**全局Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| 暂无参数 |

**全局Query参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| 暂无参数 |

**全局Body参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| 暂无参数 |

**全局认证方式**

> 无需认证

# 状态码说明

| 状态码 | 中文描述 |
| --- | ---- |
| 暂无参数 |

# 金币相关接口

> 创建人: 阿波罗

> 更新人: 阿波罗

> 创建时间: 2025-01-09 21:25:49

> 更新时间: 2025-01-09 22:05:02

```text
暂无描述
```

**目录Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| 暂无参数 |

**目录Query参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| 暂无参数 |

**目录Body参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| 暂无参数 |

**目录认证信息**

> 继承父级

**Query**

## 对局开始前金币检查接口

> 创建人: 阿波罗

> 更新人: 阿波罗

> 创建时间: 2025-01-09 23:44:12

> 更新时间: 2025-01-11 04:39:27

```text
暂无描述
```

**接口状态**

> 开发中

**接口URL**

> https://api.luckybooms.com/api/game/check_coins

| 环境  | URL |
| --- | --- |


**请求方式**

> POST

**Content-Type**

> json

**请求Body参数**

```javascript
{
    "game_key": "abc123xyz789",       // 游戏服务器颁发的安全验证key，用于验证请求合法性
    "ids": ["25", "26", "27", "28", "29"]  // 需要检查金币的玩家ID数组
}
```

**认证方式**

> 继承父级

**响应示例**

* 成功(200)

```javascript
{
    "code": 0, // 状态码，0表示成功
    "data": {
        "user_coins": [ // 玩家金币数组，顺序与请求的user_ids一致
            {
                "id": "user1", // 玩家ID
                "coins": 1000 // 当前持有金币数
            },
            {
                "id": "user2",
                "coins": 1000
            },
            {
                "id": "user3",//玩家
                "coins": 1000
            },
            {
                "id": "user4",
                "coins": 1000
            },
            {
                "id": "user5",
                "coins": 1000
            }
        ]
    }
}
```

* 失败(404)

```javascript
暂无数据
```

**Query**

## 游戏正式开始接口

> 创建人: 阿波罗

> 更新人: 阿波罗

> 创建时间: 2025-01-10 21:05:53

> 更新时间: 2025-02-13 23:27:08

```text
暂无描述
```

**接口状态**

> 开发中

**接口URL**

> https://api.luckybooms.com/api/game/start

| 环境  | URL |
| --- | --- |


**请求方式**

> POST

**Content-Type**

> json

**请求Body参数**

```javascript
{
    "game_key": "abc123xyz789",       // 游戏服务器安全验证key
    "room_id": "room_123",            // 房间ID
    "game_id": "game_456",            // 游戏ID
    "game_type": "poker",             // 游戏类型
    "bet_amount": 100,                // 每人下注金额
    "players": [                      // 参与游戏的玩家ID数组
        "27",                          // 真实玩家ID
        "28",
        "rob_3321",                      // 机器人ID (前缀rob_)
        "rob_3333"
    ]
}
```

**认证方式**

> 继承父级

**响应示例**

* 成功(200)

```javascript
{
    "code": 0,                        // 状态码，0表示成功，1表示部分或全部玩家金币不足
    "msg": "部分玩家金币不足",         // 当code不为0时的错误信息
    "data": {
        "can_start": false,           // 是否可以开始游戏（所有玩家都满足条件才为true）
        "players": [                  // 所有玩家的状态
            {
                "id": "user1",
                "deducted": true,      // 是否成功扣除
                "remaining_coins": 900, // 当前剩余金币（如果扣除成功）
                "current_coins": 50,    // 当前持有金币（如果扣除失败）
                "error": null          // 成功时为null，失败时显示具体原因
            },
            {
                "id": "user2",
                "deducted": false,
                "remaining_coins": null,
                "current_coins": 50,
                "error": "金币不足"
            }
            // ... 其他玩家
        ]
    }
}
```

* 失败(404)

```javascript
暂无数据
```

**Query**

## 游戏结算接口

> 创建人: 阿波罗

> 更新人: 阿波罗

> 创建时间: 2025-01-09 23:05:54

> 更新时间: 2025-01-13 01:45:53

```text
暂无描述
```

**接口状态**

> 开发中

**接口URL**

> https://api.luckybooms.com/api/game/settle

| 环境  | URL |
| --- | --- |


**请求方式**

> POST

**Content-Type**

> json

**请求Body参数**

```javascript
// RAW格式请求体：包含游戏结果和玩家得分情况
{
    "game_key": "abc123xyz789",       // 游戏服务器颁发的安全验证key，用于验证请求合法性
    "room_id": "room_12345",          // 房间唯一标识
    "game_id": "game_67890",          // 本局游戏的唯一标识
    "game_type": "five_player_game",  // 游戏类型（5人场）
    "bet_amount": 100,                // 每位玩家的下注金额
    "total_pool": 500,                // 总奖池金额（5人 × 100）
    "platform_rate": 0.1,             // 平台抽水比例（10%）
    "players": [                      // 所有参与玩家的结算信息
        {
            "id": "25",       // 玩家1的用户ID
            "is_winner": true,        // 是否获胜
            "extra_coins": 5          // 额外获得的金币（不含本金）
        },
        {
            "id": "26",       // 玩家2的用户ID
            "is_winner": false,       // 未获胜
            "extra_coins": 15          // 未获得额外金币
        },
        {
            "id": "27",       // 玩家3的用户ID
            "is_winner": false,
            "extra_coins": 0
        },
        {
            "id": "28",       // 玩家4的用户ID
            "is_winner": false,
            "extra_coins": 0
        },
        {
            "id": "29",       // 玩家5的用户ID
            "is_winner": false,
            "extra_coins": 0
        }
    ]
}
```

**认证方式**

> 继承父级

**响应示例**

* 成功(200)

```javascript
{
    "code": 0,                        // 状态码，0表示成功
    "data": {
        "game_key": "abc123xyz789",   // 游戏服务器的安全验证key
        "room_id": "room_12345",      // 房间ID
        "game_id": "game_67890",      // 对局ID
        "game_type": "five_player_game", // 游戏类型
        "bet_amount": 100,            // 每位玩家的下注金额
        "total_pool": 500,            // 总奖池金额
        "platform_rate": 0.1,         // 平台抽水比例
        "platform_coins": 50,         // 平台抽水金额（总奖池 × 抽水比例）
        "actual_pool": 450,           // 实际分配奖池（总奖池 - 平台抽水）
        "players": [                  // 所有玩家的最终结算信息
            {
                "id": "1",   // 玩家1的用户ID
                "is_winner": true,    // 获胜状态
                "bet_amount": 100,    // 下注金额
                "extra_coins": 5,     // 额外获得的金币
                "total_coins": 1105   // 结算后的总金币（原有金币 + 本金 + 额外获得金币）
            },
            {
                "id": "user2",   // 玩家2的用户ID
                "is_winner": false,   // 未获胜
                "bet_amount": 100,    // 下注金额
                "extra_coins": 0,     // 未获得额外金币
                "total_coins": 900    // 结算后的总金币（原有金币 - 下注金额）
            },
            {
                "id": "user3",   // 玩家3的用户ID
                "is_winner": false,
                "bet_amount": 100,
                "extra_coins": 0,
                "total_coins": 900
            },
            {
                "id": "user4",   // 玩家4的用户ID
                "is_winner": false,
                "bet_amount": 100,
                "extra_coins": 0,
                "total_coins": 900
            },
            {
                "id": "user5",   // 玩家5的用户ID
                "is_winner": false,
                "bet_amount": 100,
                "extra_coins": 0,
                "total_coins": 900
            }
        ]
    }
}
```

* 失败(404)

```javascript
暂无数据
```

**Query**

# 机器人相关接口

> 创建人: 阿波罗

> 更新人: 阿波罗

> 创建时间: 2025-01-15 04:33:28

> 更新时间: 2025-01-15 04:33:32

```text
暂无描述
```

**目录Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| 暂无参数 |

**目录Query参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| 暂无参数 |

**目录Body参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| 暂无参数 |

**目录认证信息**

> 继承父级

**Query**

## 机器人获取接口

> 创建人: 阿波罗

> 更新人: 阿波罗

> 创建时间: 2025-01-15 04:36:05

> 更新时间: 2025-01-15 04:41:41

```text
暂无描述
```

**接口状态**

> 开发中

**接口URL**

> https://api.luckybooms.com/api/robot/get_robots?game_key=abc123xyz789&count=2

| 环境  | URL |
| --- | --- |


**请求方式**

> GET

**Content-Type**

> none

**请求Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| content_type | application/x-www-form-urlencoded | String | 是 | - |

**请求Query参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| game_key | abc123xyz789 | String | 是 | - |
| count | 2 | String | 是 | - |

**认证方式**

> 继承父级

**响应示例**

* 成功(200)

```javascript
暂无数据
```

* 失败(404)

```javascript
暂无数据
```

**请求Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| content_type | application/x-www-form-urlencoded | String | 是 | - |

**Query**

## 释放机器人接口

> 创建人: 阿波罗

> 更新人: 阿波罗

> 创建时间: 2025-01-15 04:36:57

> 更新时间: 2025-01-15 05:05:19

```text
暂无描述
```

**接口状态**

> 开发中

**接口URL**

> https://api.luckybooms.com/api/robot/release_robot

| 环境  | URL |
| --- | --- |


**请求方式**

> POST

**Content-Type**

> json

**请求Body参数**

```javascript
{
    "game_key": "abc123xyz789",
    "robot_ids": [2100,3031]
}
```

**认证方式**

> 继承父级

**响应示例**

* 成功(200)

```javascript
{
    "code": 0,  // 状态码: 0 表示成功
    "message": "成功释放 1 个机器人；以下ID的机器人已经是空闲状态：3031",  // 操作结果的描述信息
    "data": {  // 详细数据
        "total_requested": 2,  // 请求释放的机器人总数
        "successfully_released": 1,  // 成功释放的机器人数量
        "already_idle": [  // 已经处于空闲状态的机器人ID列表
            3031
        ],
        "released_ids": [  // 本次成功释放的机器人ID列表
            2100
        ]
    }
}
```

* 失败(404)

```javascript
暂无数据
```

**Query**

## 释放所有机器人接口

> 创建人: 阿波罗

> 更新人: 阿波罗

> 创建时间: 2025-01-21 17:57:49

> 更新时间: 2025-01-21 18:01:21

```text
暂无描述
```

**接口状态**

> 开发中

**接口URL**

> https://api.luckybooms.com/api/robot/release_all_robots?game_key=abc123xyz789

| 环境  | URL |
| --- | --- |


**请求方式**

> POST

**Content-Type**

> none

**请求Query参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| game_key | abc123xyz789 | String | 是 | - |

**认证方式**

> 继承父级

**响应示例**

* 成功(200)

```javascript
暂无数据
```

* 失败(404)

```javascript
暂无数据
```

**Query**

# 国际化多语言配置

> 创建人: 普洛透斯

> 更新人: 阿波罗

> 创建时间: 2024-11-19 09:49:03

> 更新时间: 2025-01-06 23:12:11

```text
暂无描述
```

**目录Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| 暂无参数 |

**目录Query参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| 暂无参数 |

**目录Body参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| 暂无参数 |

**目录认证信息**

> 继承父级

**Query**

## 语言获取全局

> 创建人: 阿波罗

> 更新人: 阿波罗

> 创建时间: 2024-11-04 22:10:58

> 更新时间: 2025-01-08 01:20:37

```text
暂无描述
```

**接口状态**

> 开发中

**接口URL**

> https://api.luckybooms.com/api/config/seting

| 环境  | URL |
| --- | --- |


**请求方式**

> GET

**Content-Type**

> none

**请求Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| token | 969aa3259f3bb24ebd24fa8fe49b3782 | String | 是 | 填写token时，根据该用户国家的语言进行返回，token为空默认中文 |

**认证方式**

> 继承父级

**响应示例**

* 成功(200)

```javascript
{
    // ========================
    // 多语言整合配置文档
    // 包含所有功能模块的多语言配置
    // 目前支持：中文(zh-CN)、英语(en-US)、繁体中文(zh-TW)、葡萄牙语(pt-BR)、日语(ja-JP)、韩语(ko-KR)、安圭拉(en-AI)
    // ========================
    // 中文配置部分
    "zh-CN": {
        // 全局基础配置
        "globalConfig": {
            // 基础信息配置
            "basic": {
                "language": "zh-CN", // 语言代码
                "region": "CN", // 地区代码
                "nativeName": "中国", // 本地显示名称
                "flagUrl": "https://lucky-us.oss-us-east-1.aliyuncs.com/flag/CN.png", // 国旗图标
                "phoneCode": "86", // 国际电话区号
                "countryCode": "CN", // ISO 3166-1 国家代码
                "countryName": "China", // 英文国家名
                "chineseName": "中国", // 中文国家名
                "currencyCode": "CNY", // ISO 4217 货币代码
                "currencySymbol": "¥" // 货币符号
            },
            // Logo配置
            "logo": {
                "mainLogo": "https://xxzs-xg.oss-cn-hongkong.aliyuncs.com/webp/LOGO.png", // 主Logo
                "loginLogo": "https://xxzs-xg.oss-cn-hongkong.aliyuncs.com/webp/LOGO.png", // 登录页Logo
                "registerLogo": "https://xxzs-xg.oss-cn-hongkong.aliyuncs.com/webp/LOGO.png" // 注册页Logo
            },
            // 图标资源配置
            "icons": {
                "withdrawal": "https://example.com/icons/withdrawal.png", // 提现图标
                "victory": "https://example.com/icons/victory.png", // 胜利图标
                "defeat": "https://example.com/icons/defeat.png", // 失败图标
                "flags": "https://example.com/icons/flags.png", // 国旗图标
                // VIP等级图标
                "vip0icon": "https://example.com/icons/vip0.png",
                "vip1icon": "https://example.com/icons/vip1.png",
                "vip2icon": "https://example.com/icons/vip2.png",
                "vip3icon": "https://example.com/icons/vip3.png",
                "vip4icon": "https://example.com/icons/vip4.png",
                "vip5icon": "https://example.com/icons/vip5.png",
                "vip6icon": "https://example.com/icons/vip6.png",
                "vip7icon": "https://example.com/icons/vip7.png",
                "vip8icon": "https://example.com/icons/vip8.png",
                "vip9icon": "https://example.com/icons/vip9.png",
                "vip10icon": "https://example.com/icons/vip10.png"
            },
            // 背景图片配置
            "backgrounds": {
                "demoArea": "https://example.com/bg/demo.png", // 试玩区域背景
                "inviteArea": "https://example.com/bg/invite.png", // 邀请区域背景
                "coinArea1": "https://lucky-us.oss-us-east-1.aliyuncs.com/image/coinArea1.png", // 金币区域背景1
                "coinArea2": "https://lucky-us.oss-us-east-1.aliyuncs.com/image/coinArea2.png", // 金币区域背景2
                "coinArea3": "https://lucky-us.oss-us-east-1.aliyuncs.com/image/coinArea3.png" // 金币区域背景3
            },
            // 通用文本配置
            "common": {
                // 状态文本
                "status": {
                    "processing": "处理中", // 处理中状态
                    "success": "成功", // 成功状态
                    "failed": "失败", // 失败状态
                    "pending": "待审核", // 待审核状态
                    "win": "胜利", // 胜利状态
                    "lose": "败", // 失败状态
                    "claimable": "立即领取" // 可领取状态
                },
                // 按钮文本
                "buttons": {
                    "confirm": "确定", // 确认按钮
                    "cancel": "取消", // 取消按钮
                    "submit": "提交", // 提交按钮
                    "send": "发送", // 发送按钮
                    "share": "分享", // 分享按钮
                    "copy": "复制", // 复制按钮
                    "search": "搜索" // 搜索按钮
                },
                // 错误提示
                "errors": {
                    "network": "网络错误，请稍后重试", // 网络错误提示
                    "required": "该字段为必填项", // 必填项提示
                    "format": "格式不正确", // 格式错误提示
                    "password": "密码格式不正确", // 密码格式错误
                    "email": "邮箱格式不正确" // 邮箱格式错误
                }
            },
            // 认证页面配置
            "authPages": {
                // 注册页面
                "register": {
                    "emailPlaceholder": "请输入您的邮箱", // 邮箱输入提示
                    "passwordPlaceholder": "请输入您的密码", // 密码输入提示
                    "confirmPasswordPlaceholder": "请再次确认密码", // 确认密码提示
                    "phonePlaceholder": "请输入您的手机号", // 手机号输入提示
                    // 手机号国际化配置
                    "phoneWithCountry": {
                        "prefix": "+86", // 电话区号
                        "flag": "path/to/flag.png", // 国旗图标
                        "placeholder": "请输入您的手机号" // 手机号输入提示
                    },
                    "inviteCodePlaceholder": "请输入您的邀请码", // 邀请码输入提示
                    "registerButton": "立即注册", // 注册按钮
                    "hasAccount": "已经有账户？", // 已有账户提示
                    "loginNow": "立即登录" // 登录链接
                },
                // 登录页面
                "login": {
                    "usernamePlaceholder": "请输入您的用户名/邮箱", // 用户名输入提示
                    "passwordPlaceholder": "请输入您的密码", // 密码输入提示
                    "rememberMe": "记住用户名/密码", // 记住登录选项
                    "forgotPassword": "忘记密码？", // 忘记密码链接
                    "loginButton": "登录", // 登录按钮
                    "registerButton": "注册", // 注册按钮
                    // 验证码配置
                    "verificationCode": {
                        "placeholder": "请输入验证码", // 验证码输入提示
                        "getButton": "获取验证码", // 获取验证码按钮
                        "countdown": "{time}秒后重新获取", // 倒计时文本
                        "resend": "重新发送", // 重新发送按钮
                        "tips": "验证码已发送至您的手机" // 发送成功提示
                    }
                },
                // 忘记密码页面
                "forgotPassword": {
                    "emailPlaceholder": "请输入您的邮箱", // 邮箱输入提示
                    "codePlaceholder": "请输入验证码", // 验证码输入提示
                    "getCode": "获取验证码", // 获取验证码按钮
                    "passwordPlaceholder": "请输入密码", // 新密码输入提示
                    "confirmPasswordPlaceholder": "请再次输入密码" // 确认密码提示
                }
            }
        },
        "userCenter": {
            // 我的账户
            "myAccount": {
                "withdrawableBalance": "可提现余额：", // 余额标签
                "withdrawIcon": "path/to/withdraw-icon.png", // 提现图标
                // 个人资料
                "profile": {
                    "title": "个人档案", // 标题
                    // 头像设置
                    "avatar": {
                        "changeAvatar": "换一个头像？", // 更换头像按钮
                        "selectAvatar": "请选择一个头像", // 选择提示
                        "uploadOwn": "上传一张自己的？" // 上传选项
                    },
                    // 昵称设置
                    "nickname": {
                        "label": "用户昵称", // 昵称标签
                        "change": "换一个昵称？" // 修改按钮
                    },
                    // 邮箱设置
                    "email": {
                        "label": "用户邮箱", // 邮箱标签
                        "change": "修改邮箱？" // 修改按钮
                    },
                    // 手机号设置
                    "phone": {
                        "label": "手机号", // 手机号标签
                        "change": "修改手机号？" // 修改按钮
                    }
                },
                // 密码修改
                "changePassword": {
                    "title": "更改登录密码", // 标题
                    // 当前密码
                    "currentPassword": {
                        "label": "当前密码", // 标签
                        "placeholder": "请输入您的当前密码" // 输入提示
                    },
                    // 新密码
                    "newPassword": {
                        "label": "新登录密码", // 标签
                        "placeholder": "请输入您新的密码" // 输入提示
                    },
                    // 确认密码
                    "confirmPassword": {
                        "label": "确认密码", // 标签
                        "placeholder": "请再次确认您的新密码" // 输入提示
                    }
                },
                // 交易密码
                "transactionPassword": {
                    "title": "更改交易密码", // 标题
                    // 当前密码
                    "current": {
                        "label": "当前交易密码", // 标签
                        "placeholder": "请输入您当前的交易密码" // 输入提示
                    },
                    // 新密码
                    "new": {
                        "label": "新交易密码", // 标签
                        "placeholder": "请输入你新的交易密码" // 输入提示
                    },
                    // 确认密码
                    "confirm": {
                        "label": "确认交易密码", // 标签
                        "placeholder": "请再次确认您新的交易密码" // 输入提示
                    },
                    // 找回密码
                    "forgot": {
                        "title": "找回交易密码", // 标题
                        "contactMethod": "电子邮箱/手机号", // 联系方式
                        "usePhone": "使用手机号找回？点击这里", // 切换选项
                        "phone": "手机号码", // 手机号标签
                        "sendButton": "发送", // 发送按钮
                        // 验证码
                        "verificationCode": {
                            "label": "验证码", // 标签
                            "placeholder": "请输入您收到的验证码" // 输入提示
                        },
                        // 新密码
                        "newPassword": {
                            "label": "新交易密码", // 标签
                            "placeholder": "请输入您新的交易密码" // 输入提示
                        },
                        "confirmButton": "确定" // 确认按钮
                    }
                },
                // 推荐系统
                "myRecommendations": {
                    "title": "我的推荐", // 标题
                    // 统计数据
                    "stats": {
                        "totalInvites": "总邀请人数", // 总邀请数
                        "totalIncome": "总收入", // 总收入
                        "todayInvites": "今日邀请人数", // 今日邀请
                        "todayIncome": "今日收入", // 今日收入
                        "monthlyInvites": "本月邀请人数", // 本月邀请
                        "monthlyIncome": "本月收入", // 本月收入
                        "firstTimeInvites": "首次邀请人数", // 首次邀请
                        "totalCommission": "累计佣金" // 累计佣金
                    },
                    // 邀请信息
                    "invite": {
                        "message": "请将以下邀请链接分享给您的朋友加入，您将获得丰厚的金币", // 邀请提示
                        "inviteCode": "邀请码", // 邀请码标签
                        "shareUrl": "分享邀请码URL" // 分享链接
                    },
                    // 子页面
                    "sections": {
                        "myTeam": "我的团队", // 团队页面
                        "teamBets": "团队投注", // 投注页面
                        "bonus": "奖金", // 奖金页面
                        "statistics": "统计" // 统计页面
                    }
                },
                // 历史记录
                "history": {
                    "coinDetails": "金币明细", // 金币明细
                    "betting": "投注", // 投注记录
                    "win": "https://tksc1.oss-cn-hongkong.aliyuncs.com/win%20(2).png", // 胜利图标
                    "lose": "https://tksc1.oss-cn-hongkong.aliyuncs.com/out.png", // 失败图标
                    // 充值记录
                    "recharge": {
                        "processing": "处理中", // 处理中状态
                        "success": "充值成功", // 成功状态
                        "failed": "充值失败" // 失败状态
                    },
                    // 提现记录
                    "withdrawal": {
                        "pending": "待审核", // 待审核状态
                        "success": "提现成功", // 成功状态
                        "failed": "提现失败" // 失败状态
                    }
                }
            },
            // 资讯中心
            "myInfo": {
                "title": "我的资讯", // 标题
                "totalBets": "累计投注", // 总投注
                "totalDeposits": "累计存款", // 总存款
                "upgradeMessage": "完成以上目标将提升为..." // 升级提示
            },
            // VIP中心
            "vipCenter": {
                "title": "会员中心", // 标题
                "currentLevel": "我目前的会员级别", // 当前等级
                "totalBets": "累计投注", // 总投注
                "totalDeposits": "累计存款", // 总存款
                "upgradeMessage": "完成以上目标将提升为...", // 升级提示
                "claimBonus": "领取奖金", // 领取按钮
                "dailyBonus": "每日奖金", // 每日奖金
                "weeklyBonus": "每周奖金", // 每周奖金
                "monthlyBonus": "每月奖金", // 每月奖金
                "claimButton": "立即领取" // 领取按钮
            }
        },
        // 页脚配置
        "footer": {
            "customerService": "更多细节请参阅我们的VIP频道", // VIP频道提示
            "customerServiceUrl": "https://example.com/vip-channel", // VIP频道链接
            "gameIntro": "LUCKYBOMBS,体验这款重新构思的经典扫雷游戏所带来的刺激。与传统的扫雷游戏依赖逻辑和推理不同,这个变体完全基于运气，创造了令人兴奋和不可预测的游戏体验。", // 游戏介绍
            // 底部导航
            "navigation": [
                {
                    "name": "游戏", // 游戏入口
                    "url": "navigation-url-1" // 游戏链接
                },
                {
                    "name": "分享", // 分享功能
                    "url": "navigation-url-2" // 分享链接
                },
                {
                    "name": "兑换", // 兑换功能
                    "url": "navigation-url-3" // 兑换链接
                },
                {
                    "name": "我的", // 个人中心
                    "url": "navigation-url-4" // 个人中心链接
                }
            ]
        }
    }
}
```

* 失败(404)

```javascript
暂无数据
```

**请求Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| token | 969aa3259f3bb24ebd24fa8fe49b3782 | String | 是 | 填写token时，根据该用户国家的语言进行返回，token为空默认中文 |

**Query**

## 获取国家语言列表

> 创建人: 阿波罗

> 更新人: 阿波罗

> 创建时间: 2024-11-05 01:52:37

> 更新时间: 2025-01-06 18:28:42

```text
暂无描述
```

**接口状态**

> 开发中

**接口URL**

> https://api.luckybooms.com/api/config/languages

| 环境  | URL |
| --- | --- |


**请求方式**

> GET

**Content-Type**

> form-data

**认证方式**

> 继承父级

**响应示例**

* 成功(200)

```javascript
{
    "code": 200,      // 响应状态码，200表示请求成功
    "message": "请求成功",  // 响应信息
    "data": [         // 数据数组，包含多个国家信息
        {
            "id": 47,                // 数据库ID
            "languagecode": "zh",    // 语言代码（中文）
            "nativeName": "中国",     // 本地语言名称
            "flagUrl": "https://cdn.example.com/flags/cn.png",  // 国旗图片URL
            "phoneCode": "86",       // 国际电话区号
            "countryCode": "CN",     // 国家二字代码（ISO 3166-1）
            "countryName": "China",  // 英文国家名
            "chineseName": "中国",    // 中文国家名
            "currencyCode": "CNY",   // 货币代码
            "currencySymbol": "¥",   // 货币符号
            "status": 1              // 状态（1表示启用）
        },
        {
            "id": 224,
            "languagecode": "es",    // 语言代码（西班牙语）
            "nativeName": "Venezuela", // 本地语言名称
            "flagUrl": "https://cdn.example.com/flags/ve.png",
            "phoneCode": "58",       // 委内瑞拉电话区号
            "countryCode": "VE",     // 委内瑞拉国家代码
            "countryName": "Venezuela",
            "chineseName": "委内瑞拉",
            "currencyCode": "VES",   // 委内瑞拉货币代码
            "currencySymbol": "Bs.S", // 委内瑞拉货币符号
            "status": 1
        },
        {
            "id": 226,
            "languagecode": "en",    // 语言代码（英语）
            "nativeName": "U.S. Virgin Islands",
            "flagUrl": "https://cdn.example.com/flags/vi.png",
            "phoneCode": "1340",     // 美属维尔京群岛电话区号
            "countryCode": "VI",     // 美属维尔京群岛国家代码
            "countryName": "U.S. Virgin Islands",
            "chineseName": "美属维尔京群岛",
            "currencyCode": "USD",   // 美元货币代码
            "currencySymbol": "$",   // 美元符号
            "status": 1
        },
        {
            "id": 227,
            "languagecode": "vi",    // 语言代码（越南语）
            "nativeName": "Việt Nam", // 越南语国家名
            "flagUrl": "https://cdn.example.com/flags/vn.png",
            "phoneCode": "84",       // 越南电话区号
            "countryCode": "VN",     // 越南国家代码
            "countryName": "Vietnam",
            "chineseName": "越南",
            "currencyCode": "VND",   // 越南盾货币代码
            "currencySymbol": "₫",   // 越南盾符号
            "status": 1
        }
    ]
}
```

| 参数名 | 示例值 | 参数类型 | 参数描述 |
| --- | --- | ---- | ---- |
| code | 76 | Number | 状态码 |
| message | success | String | 返回消息 |
| data | - | Object | 数据 |
| data.language_list | - | Array | 语言列表 |
| data.language_list.languagecode | en-AU | String | 语言代码 |
| data.language_list.nativeName | Australia | String | 语言本地名称 |
| data.language_list.flagUrl | https://cdn.example.com/flags/au.png | String | 语言旗帜图片URL |
| data.language_list.phoneCode | +61 | String | 电话区号 |

* 失败(404)

```javascript
暂无数据
```

**Query**

## 选择国家语言

> 创建人: 阿波罗

> 更新人: 阿波罗

> 创建时间: 2024-11-05 01:56:50

> 更新时间: 2025-01-06 23:13:03

```text
暂无描述
```

**接口状态**

> 开发中

**接口URL**

> https://api.luckybooms.com/api/config/get_languages

| 环境  | URL |
| --- | --- |


**请求方式**

> POST

**Content-Type**

> form-data

**请求Body参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| languagecode | zh-CN | String | 是 | 参数值填写语言代码例如：zh-CN |

**认证方式**

> 继承父级

**响应示例**

* 成功(200)

```javascript
## 全局语言配置
***配置信息***
json
{
  "code": 200,                 // 响应状态码
  "message": "请求成功",       // 响应消息
  "data": {                    // 响应数据
    // 中文配置
    "zh-CN": {
      // 注册页面配置
      "register": {
        "logo": "https://example.com/images/placeholder.jpg", // 注册页面的LOGO图片URL，如果不设置则使用通用LOGO
        "username": "请输入您的账号", // 用户名输入框提示文字
        "password": "请输入您的密码", // 密码输入框提示文字
        "confirmPassword": "请再次输入密码", // 确认密码输入框提示文字
        "email": "请输入电子邮件", // 电子邮件输入框提示文字
        "registerButton": "立即注册", // 注册按钮文字
        "haveAccount": "已经有账户？", // 已有账户提示文字
        "loginLink": "立即登录" // 登录链接文字
      },
      // 登录页面配置（首页）
      "login": {
        "logo": "https://example.com/images/placeholder.jpg", // 登录页面的LOGO图片URL，如果不设置则使用通用LOGO
        "username": "请输入您的用户名/邮箱", // 用户名/邮箱输入框提示文字
        "password": "请输入您的密码", // 密码输入框提示文字
        "rememberMe": "记住用户名/密码", // 记住登录信息选项文字
        "forgotPassword": "忘记密码？", // 忘记密码链接文字
        "loginButton": "登录", // 登录按钮文字
        "registerLink": "注册" // 注册链接文字
      },
      // 忘记密码页面配置
      "forgotPassword": {
        "logo": "https://example.com/images/placeholder.jpg", // 忘记密码页面的LOGO图片URL，如果不设置则使用通用LOGO
        "email": "请输入您的邮箱", // 邮箱输入框提示文字
        "verificationCode": "请输入验证码", // 验证码输入框提示文字
        "getVerificationCode": "获取验证码", // 获取验证码按钮文字
        "newPassword": "请输入新密码", // 新密码输入框提示文字
        "confirmNewPassword": "请再次输入新密码", // 确认新密码输入框提示文字
        "resetButton": "重置密码" // 重置密码按钮文字
      },
      // 游戏首页配置
      "gamePage": {
        "logo": "https://example.com/images/placeholder.jpg", // 游戏首页LOGO图片的URL，如果不设置则使用通用LOGO
        "roomInput": "请输入房间号码", // 输入房间号码的提示文字
        "search": "搜索", // 搜索按钮文字
        "playerCount": "人数", // 显示游戏人数的文字
        "trialImage": "https://example.com/images/placeholder.jpg", // 试玩功能的图片URL
        "inviteImage": "https://example.com/images/placeholder.jpg", // 邀请功能的图片URL
        "goldArea1Image": "https://example.com/images/placeholder.jpg", // 金币1区的图片URL
        "goldArea2Image": "https://example.com/images/placeholder.jpg", // 金币2区的图片URL
        "goldArea3Image": "https://example.com/images/placeholder.jpg" // 金币3区的图片URL
      },
      // 创建房间配置
      "createRoom": {
        "title": "创建房间", // 创建房间页面的标题
        "roomName": "房间名称", // 房间名称输入框的标签
        "roomID": "房间ID", // 房间ID输入框的标签
        "playerCount": "人数", // 人数选择的标签
        "entryFee": "入场费", // 入场费设置的标签
        "minGoldCoins": "最低金币" // 最低金币要求的标签
      },
      // 分享海报页配置
      "sharePoster": {
        "share": "分享", // 分享按钮文字
        "copy": "复制" // 复制按钮文字
      },
      // 进入匹配页配置
      "matchingPage": {
        "prompt": "提示", // 匹配页面的提示文字
        "playerIcon": "人", // 表示玩家的图标或文字
        "entryFee": "入场费", // 显示入场费的标签
        "matching": "匹配中...", // 正在匹配的状态文字
        "cancel": "取消" // 取消匹配的按钮文字
      }
    }
  }
}
```

* 失败(404)

```javascript
暂无数据
```

**Query**

## 各类游戏相关接口

> 创建人: 阿波罗

> 更新人: 阿波罗

> 创建时间: 2025-01-08 00:53:07

> 更新时间: 2025-01-08 00:53:12

```text
暂无描述
```

**目录Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| 暂无参数 |

**目录Query参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| 暂无参数 |

**目录Body参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| 暂无参数 |

**目录认证信息**

> 继承父级

**Query**

### LBOM游戏

> 创建人: 阿波罗

> 更新人: 阿波罗

> 创建时间: 2025-01-08 00:53:37

> 更新时间: 2025-01-08 01:28:10

```text
暂无描述
```

**接口状态**

> 开发中

**接口URL**

> https://api.luckybooms.com/api/config/game_center

| 环境  | URL |
| --- | --- |


**请求方式**

> GET

**Content-Type**

> none

**请求Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| token | 7109eb99e41cbe9ca985840d0da94f93 | String | 是 | - |

**认证方式**

> 继承父级

**响应示例**

* 成功(200)

```javascript
{
    "code": 200,  // 接口状态码
    "message": "请求成功",  // 接口响应信息
    "data": {
        "basic": {  // 基础信息配置
            "languagecode": "zh",  // 语言代码（中文）
            "nativeName": "中国",  // 本地语言名称
            "flagUrl": "https://cdn.example.com/flags/cn.png",  // 国旗图片地址
            "phoneCode": "86",  // 国际电话区号
            "countryCode": "CN",  // 国家二字码
            "countryName": "China",  // 英文国家名称
            "chineseName": "中国",  // 中文国家名称
            "currencyCode": "CNY",  // 货币代码（人民币）
            "currencySymbol": "¥"  // 货币符号
        },
        "luckyBooms": {  // 幸运爆炸游戏相关配置
            "home": {  // 首页配置
                "roomNumberPlaceholder": "请输入房间号码",  // 房间号输入框占位文本
                "roomNumberPlaceholderButton": "搜索",  // 搜索按钮文本
                "demoAreaTitle": "五人房立即开始试玩",  // 试玩区域标题
                "demoAreaButton": "立即试试",  // 试玩按钮文本
                "inviteAreaText": "请邀请你的好友一起加入吧！",  // 邀请区域文本
                "playerCount": "-人数"  // 玩家数量显示格式
            },
            "createRoom": {  // 创建房间配置
                "title": "创建房间",  // 页面标题
                "roomName": "房间名称",  // 房间名称标签
                "roomId": "房间ID",  // 房间ID标签
                "playerCount": "人数",  // 人数标签
                "entryFee": "入场费",  // 入场费标签
                "minCoins": "最低5金币"  // 最低金币要求提示
            },
            "share": {  // 分享功能配置
                "shareButton": "分享",  // 分享按钮文本
                "copyButton": "复制"  // 复制按钮文本
            },
            "matching": {  // 匹配系统配置
                "tip": "提示",  // 提示标签
                "playerUnit": "人",  // 人数单位
                "entryFee": "入场费",  // 入场费标签
                "matchingText": "匹配中...",  // 匹配状态文本
                "buttons": {
                    "cancel": "取消匹配"  // 取消匹配按钮文本
                }
            },
            "preparation": {  // 准备阶段配置
                "readyTip": "做好准备，马上开始...",  // 准备提示文本
                "readyButton": "准备好了"  // 准备按钮文本
            }
        },
        "gamePage": {  // 游戏页面配置
            "win": "获胜",  // 获胜状态文本
            "out": "淘汰"  // 淘汰状态文本
        },
        "winPage": {  // 胜利页面配置
            "congratsMessage": "获胜者",  // 胜利提示文本
            "buttons": {
                "again": "再来一局",  // 再玩一次按钮文本
                "quit": "退出游戏"  // 退出游戏按钮文本
            }
        },
        "propsPage": {  // 道具页面配置
            "title": "道具页面",  // 页面标题
            "props": {
                "prop1": {
                    "name": "跳过道具",  // 道具1名称
                    "description": "道具说明"  // 道具1描述
                },
                "prop2": {
                    "name": "透视镜",  // 道具2名称
                    "description": "道具说明"  // 道具2描述
                }
            },
            "buttons": {
                "use": "使用道具"  // 使用道具按钮文本
            }
        }
    }
}

```

* 失败(404)

```javascript
暂无数据
```

**请求Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| token | 7109eb99e41cbe9ca985840d0da94f93 | String | 是 | - |

**Query**

### 游戏中获取用户当前金币数

> 创建人: leon

> 更新人: leon

> 创建时间: 2025-01-09 22:00:59

> 更新时间: 2025-01-09 22:00:59

**在游戏开始阶段请求获取所有在座用户的金币数量**

**接口状态**

> 开发中

**接口URL**

> https://api.luckybooms.com/api/luckybomber/getCoins?userIDs=[1,3,5,8]

| 环境  | URL |
| --- | --- |


**请求方式**

> POST

**Content-Type**

> none

**请求Query参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| userIDs | [1,3,5,8] | String | 是 | 一组用户的id |

**认证方式**

> 继承父级

**响应示例**

* 成功(200)

```javascript
暂无数据
```

* 失败(404)

```javascript
暂无数据
```

**Query**

# 统一验证码接口

> 创建人: 阿波罗

> 更新人: 阿波罗

> 创建时间: 2024-11-07 06:28:27

> 更新时间: 2025-01-07 19:23:48

```text
暂无描述
```

**接口状态**

> 开发中

**接口URL**

> https://api.luckybooms.com/api/index/sendcode

| 环境  | URL |
| --- | --- |


**请求方式**

> POST

**Content-Type**

> form-data

**请求Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| token | - | String | 是 | - |

**请求Body参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| contactType | email | String | 是 | 验证类型：email；//邮箱验证    phone ; //手机验证 |
| contact | 38188966@qq.com | String | 是 | 具体联系方式:"user@example.com" \| "13800138000", |
| countryCode | 86 | String | 否 | 国家手机代码，若邮箱验证则无需填写 |

**认证方式**

> 继承父级

**响应示例**

* 成功(200)

```javascript
//purpose类型：
resetLoginPassword //重置登录密码
resetTransactionPassword //重置交易密码
changeEmail  //重置邮箱
changePhone  //重置手机号

{
    "code": 200,
    "message": "验证码发送成功",
    "data": {
      "expireTime": 300
    }
  }
```

* 失败(404)

```javascript
暂无数据
```

**请求Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| token | - | String | 是 | - |

**Query**

# 注册页面

> 创建人: 阿波罗

> 更新人: 阿波罗

> 创建时间: 2024-11-05 03:10:48

> 更新时间: 2025-01-17 00:07:13

```text
暂无描述
```

**接口状态**

> 开发中

**接口URL**

> https://api.luckybooms.com/api/index/register

| 环境  | URL |
| --- | --- |


**请求方式**

> POST

**Content-Type**

> form-data

**请求Body参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| email | 12153341a4552a6@gmail.com | String | 是 | 请输入您的邮箱 |
| password | ly663322 | String | 是 | 密码 |
| phoneCode | 60 | String | 是 | 国家电话代码 |
| phoneNumber | 189613276653324222252112 | String | 是 | 手机号 |
| nickname | - | String | 否 | 用户昵称（选填） |
| invitationCode | 66666666 | String | 是 | 邀请码 |

**认证方式**

> 继承父级

**响应示例**

* 成功(200)

```javascript
{
	"code": 200,
	"message": "注册成功",
	"data": {
		"id": 5,//userid
		"email": "112353456@gmail.com",//用户邮箱
		"phoneNumber": "123456378312",//手机号码
		"countrycode": "BR",//国家代码
		"flagUrl": "https://cdn.example.com/flags/br.png",//国旗图片
		"phoneCode": "+55",//国家电话代码
		"username": null,//用户名
		"password": "25d55ad283aa400af464c76d713c07ad",//加密密码
		"nickname": "",//用户昵称
		"avatar": null,//玩家头像图片地址
		"invitationCode": "C5fbqGhN",//邀请码
		"agent": 0,//上级userid
		"coins": 0,//当前金币余额
		"token": "065b1209576c3187f72950fe1a0060a0",//token
		"created_at": "2024-11-04 18:09:23"//上次登录时间
	}
}
```

* 失败(404)

```javascript
暂无数据
```

**Query**

# 登录页面

> 创建人: 快乐——sdf

> 更新人: 阿波罗

> 创建时间: 2024-11-03 07:06:42

> 更新时间: 2024-11-21 21:50:48

```text
暂无描述
```

**接口状态**

> 开发中

**接口URL**

> https://api.luckybooms.com/api/index/login

| 环境  | URL |
| --- | --- |


**请求方式**

> POST

**Content-Type**

> form-data

**请求Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| token | - | String | 否 | // 登录需要填写token,首次登录没有token可不填写 |

**请求Body参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| username | 38188966@gmail.com | String | 是 | 请输入邮箱/手机号 |
| password | ly663322 | String | 是 | - |

**认证方式**

> 继承父级

**响应示例**

* 成功(200)

```javascript
{
	"code": 200,
	"message": "注册成功",
	"data": {
		"id": 5,//userid
		"email": "112353456@gmail.com",//用户邮箱
		"phoneNumber": "123456378312",//手机号码
		"countrycode": "BR",//国家代码
		"flagUrl": "https://cdn.example.com/flags/br.png",//国旗图片
		"phoneCode": "+55",//国家电话代码
		"username": null,//用户名
		"password": "25d55ad283aa400af464c76d713c07ad",//加密密码
		"nickname": "",//用户昵称
		"avatar": null,//玩家头像图片地址
		"invitationCode": "C5fbqGhN",//邀请码
		"agent": 0,//上级userid
		"coins": 0,//当前金币余额
		"token": "065b1209576c3187f72950fe1a0060a0",//token
		"created_at": "2024-11-04 18:09:23"//上次登录时间
	}
}
```

* 失败(404)

```javascript
暂无数据
```

**请求Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| token | - | String | 否 | // 登录需要填写token,首次登录没有token可不填写 |

**Query**

# 个人中心

> 创建人: 阿波罗

> 更新人: 阿波罗

> 创建时间: 2024-11-07 03:58:20

> 更新时间: 2024-11-07 03:58:37

```text
暂无描述
```

**目录Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| 暂无参数 |

**目录Query参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| 暂无参数 |

**目录Body参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| 暂无参数 |

**目录认证信息**

> 继承父级

**Query**

## 个人中心主界面获取

> 创建人: 阿波罗

> 更新人: 阿波罗

> 创建时间: 2024-11-05 20:35:36

> 更新时间: 2025-02-19 22:26:38

```text
暂无描述
```

**接口状态**

> 开发中

**接口URL**

> https://api.luckybooms.com/api/user/center

| 环境  | URL |
| --- | --- |


**请求方式**

> GET

**Content-Type**

> none

**请求Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| token | 411c6b79252ffe299c237f573569abfe | String | 是 | - |

**认证方式**

> 继承父级

**响应示例**

* 成功(200)

```javascript
{
    "code": 200,  // 状态码，200表示成功
    "message": "成功",  // 响应消息
    "data": {  // 数据主体
        "id": 17,  // 用户ID
        "email": "38188966@gmail.com",  // 邮箱地址
        "phoneNumber": "183766122322",  // 手机号码
        "countrycode": "CN",  // 国家代码
        "flagUrl": "https://cdn.example.com/flags/cn.png",  // 国旗图片URL
        "phoneCode": "86",  // 国家电话区号
        "username": "",  // 用户名
        "password": "e9ff33af85b4fb667f8b2febefa2c035",  // 密码(加密后)
        "nickname": "user343367",  // 用户昵称
        "avatar": "",  // 头像URL
        "invitationCode": "heKZt2SN",  // 邀请码
        "agent": 0,  // 代理标识(0表示非代理)
        "coins": 0,  // 用户币额
        "token": "e7c42b37facc656954acb2896b0d0954",  // 用户登录令牌
        "created_at": "2024-11-19 08:38:18",  // 账户创建时间
        "level": 0,  // 当前用户等级
        "paypassword": "",  // 支付密码
        "betAmount": 0,  // 投注总额
        "rechargeAmount": 0,  // 充值总额
        "nextLevel": {  // 下一等级信息
            "level": 1,  // 下一等级
            "requiredBetAmount": 1000,  // 升级所需投注额
            "requiredRechargeAmount": 1000  // 升级所需充值额
        }
    }
}
```

* 失败(404)

```javascript
暂无数据
```

**请求Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| token | 411c6b79252ffe299c237f573569abfe | String | 是 | - |

**Query**

## 个人档案

> 创建人: 阿波罗

> 更新人: 阿波罗

> 创建时间: 2024-11-07 04:09:11

> 更新时间: 2024-11-07 04:09:32

```text
暂无描述
```

**目录Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| 暂无参数 |

**目录Query参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| 暂无参数 |

**目录Body参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| 暂无参数 |

**目录认证信息**

> 继承父级

**Query**

### 个人档案-获取头像列表

> 创建人: 阿波罗

> 更新人: 阿波罗

> 创建时间: 2024-11-07 03:57:54

> 更新时间: 2024-11-21 19:14:59

```text
暂无描述
```

**接口状态**

> 开发中

**接口URL**

> https://luckybooms.com/api/user/getavatars

| 环境  | URL |
| --- | --- |


**请求方式**

> GET

**Content-Type**

> none

**请求Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| token | e051dae824ef53e732d47566b817f3f2 | String | 是 | 最后存储的token |

**认证方式**

> 继承父级

**响应示例**

* 成功(200)

```javascript
{
    // 响应状态码：0-成功，其他表示失败
    "code": 200,
    // 响应信息
    "message": "success",
    // 响应数据
    "data": {
        // 头像列表
        "avatars": [
            {
                // 头像唯一标识
                "id": "1",
                // 头像访问地址
                "url": "https://cdn.example.com/avatars/default1.png",
                // 是否为当前用户选中的头像
                "isSelected": true
            },
            {
                "id": "2",
                "url": "https://cdn.example.com/avatars/default2.png",
                "isSelected": false
            },
            {
                "id": "custom_1",
                "url": "https://cdn.example.com/avatars/user/123456/1.png",
                "isSelected": false
            }
        ]
    }
}

```

* 失败(404)

```javascript
暂无数据
```

**请求Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| token | e051dae824ef53e732d47566b817f3f2 | String | 是 | 最后存储的token |

**Query**

### 个人档案-上传头像

> 创建人: 阿波罗

> 更新人: 阿波罗

> 创建时间: 2024-11-07 04:02:28

> 更新时间: 2024-11-21 21:51:18

```text
暂无描述
```

**接口状态**

> 开发中

**接口URL**

> https://api.luckybooms.com/api/user/upload

| 环境  | URL |
| --- | --- |


**请求方式**

> POST

**Content-Type**

> form-data

**请求Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| token | f3e3714643a1b495182c4ef47d40d388 | String | 是 | 最后存储的token |

**请求Body参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| image | C:\Users\Administrator\Downloads\wp\mingxi.png | File | 是 | (必填) 图片文件，支持 jpg、jpeg、png 格式 |

**认证方式**

> 继承父级

**响应示例**

* 成功(200)

```javascript
{
    // 响应状态码：200-成功，其他表示失败
    "code": 200,
    // 响应信息
    "message": "头像上传成功",
    // 响应数据
    "data": {
        // 新上传头像的唯一标识
        "id": "custom_2",
        // 新上传头像的访问地址
        "url": "https://cdn.example.com/avatars/user/123456/2.png",
        // 上传后自动设置为当前选中的头像
        "isSelected": true
    }
}

```

* 失败(404)

```javascript
暂无数据
```

**请求Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| token | f3e3714643a1b495182c4ef47d40d388 | String | 是 | 最后存储的token |

**Query**

### 选择游戏系统头像

> 创建人: 阿波罗

> 更新人: 阿波罗

> 创建时间: 2024-11-08 09:57:50

> 更新时间: 2024-11-21 19:15:23

```text
暂无描述
```

**接口状态**

> 开发中

**接口URL**

> https://luckybooms.com/api/user/modify 

| 环境  | URL |
| --- | --- |


**请求方式**

> POST

**Content-Type**

> form-data

**请求Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| token | ad92a0f2cb593f502ff769bb549ff781 | String | 是 | - |

**请求Body参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| avatarid | 1 | String | 是 | 填写头像id |

**认证方式**

> 继承父级

**响应示例**

* 成功(200)

```javascript
{
    "code": 200,
    "message": "头像修改成功",
    "data": {
        "id": "custom_2",
        "url": "https://cdn.example.com/avatars/user/123456/2.png",
        "isSelected": true
    }
}

```

* 失败(404)

```javascript
暂无数据
```

**请求Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| token | ad92a0f2cb593f502ff769bb549ff781 | String | 是 | - |

**Query**

### 个人档案-修改用户昵称

> 创建人: 阿波罗

> 更新人: 阿波罗

> 创建时间: 2024-11-07 04:05:39

> 更新时间: 2024-11-21 19:15:30

```text
暂无描述
```

**接口状态**

> 开发中

**接口URL**

> https://luckybooms.com/api/user/nickname

| 环境  | URL |
| --- | --- |


**请求方式**

> POST

**Content-Type**

> form-data

**请求Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| token | fe50a959f4b131040acb7813f6fdf676 | String | 是 | 最后存储的token |

**请求Body参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| nickname | y1colin | String | 是 | 填写修改的新昵称 |

**认证方式**

> 继承父级

**响应示例**

* 成功(200)

```javascript
{
  "code": 200,
  "message": "success",
  "data": {
    "nickname": "新昵称"
  }
}
```

* 失败(404)

```javascript
暂无数据
```

**请求Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| token | fe50a959f4b131040acb7813f6fdf676 | String | 是 | 最后存储的token |

**Query**

### 个人档案-验证并修改邮箱（暂不接）

> 创建人: 阿波罗

> 更新人: 阿波罗

> 创建时间: 2024-11-07 04:06:36

> 更新时间: 2024-11-21 19:15:35

```text
暂无描述
```

**接口状态**

> 开发中

**接口URL**

> https://luckybooms.com/api/user/emailupdate

| 环境  | URL |
| --- | --- |


**请求方式**

> POST

**Content-Type**

> form-data

**请求Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| token | - | String | 是 | 最后存储的token |

**请求Body参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| email | - | String | 是 | 请输入您的邮箱 |
| verificationCode | - | String | 是 | 请输入您的验证码 |

**认证方式**

> 继承父级

**响应示例**

* 成功(200)

```javascript
{
  "code": 200,
  "message": "邮箱修改成功",
  "data": {
    "email": "newemail@example.com"
  }
}
```

* 失败(404)

```javascript
暂无数据
```

**请求Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| token | - | String | 是 | 最后存储的token |

**Query**

### 个人档案- 验证并修改手机号（暂不接）

> 创建人: 阿波罗

> 更新人: 阿波罗

> 创建时间: 2024-11-07 05:37:54

> 更新时间: 2024-11-21 19:15:41

```text
暂无描述
```

**接口状态**

> 开发中

**接口URL**

> https://luckybooms.com/api/user/phoneupdate

| 环境  | URL |
| --- | --- |


**请求方式**

> POST

**Content-Type**

> form-data

**请求Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| token | - | String | 是 | 最后存储的token |

**请求Body参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| phone | 15333686987 | String | 是 | 手机号 |
| phonecode | 86 | String | 是 | 手机国家码 |
| verificationCode | 46589 | String | 是 | 验证码 |

**认证方式**

> 继承父级

**响应示例**

* 成功(200)

```javascript
{
  "code": 200,
  "message": "手机号修改成功",
  "data": {
    "phone": "13800138000",
    "phonecode": "86"
  }
  }
```

* 失败(404)

```javascript
暂无数据
```

**请求Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| token | - | String | 是 | 最后存储的token |

**Query**

## 更改密码

> 创建人: 阿波罗

> 更新人: 阿波罗

> 创建时间: 2024-11-07 04:10:48

> 更新时间: 2025-01-06 03:32:50

```text
暂无描述
```

**接口状态**

> 开发中

**接口URL**

> https://api.luckybooms.com/api/user/passwordchange

| 环境  | URL |
| --- | --- |


**请求方式**

> POST

**Content-Type**

> form-data

**请求Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| token | e7c42b37facc656954acb2896b0d0954 | String | 是 | - |

**请求Body参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| currentPassword | ly663322. | String | 是 | 当前密码 |
| newPassword | ly663322 | String | 是 | 新密码 |

**认证方式**

> 继承父级

**响应示例**

* 成功(200)

```javascript
{
  "code": 200,
  "message": "登录密码修改成功",
  "data": null
}
```

* 失败(404)

```javascript
暂无数据
```

**请求Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| token | e7c42b37facc656954acb2896b0d0954 | String | 是 | - |

**Query**

## 忘记更改密码-验证并重置登录密码

> 创建人: 阿波罗

> 更新人: 阿波罗

> 创建时间: 2024-11-07 06:02:51

> 更新时间: 2025-01-06 03:34:27

```text
暂无描述
```

**接口状态**

> 开发中

**接口URL**

> https://api.luckybooms.com/api/user/codepasswordchange

| 环境  | URL |
| --- | --- |


**请求方式**

> POST

**Content-Type**

> form-data

**请求Body参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| newPassword | - | String | 是 | 新密码 |
| verificationCode | - | String | 是 | 验证码 |

**认证方式**

> 继承父级

**响应示例**

* 成功(200)

```javascript
{
  "code": 200,
  "message": "登录密码修改成功",
  "data": null
}
```

* 失败(404)

```javascript
暂无数据
```

**Query**

## 更改交易密码

> 创建人: 阿波罗

> 更新人: 阿波罗

> 创建时间: 2024-11-07 04:12:17

> 更新时间: 2025-01-06 03:34:38

```text
暂无描述
```

**接口状态**

> 开发中

**接口URL**

> https://api.luckybooms.com/api/user/paypasswordchange

| 环境  | URL |
| --- | --- |


**请求方式**

> POST

**Content-Type**

> form-data

**请求Body参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| currentPassword | - | String | 是 | 当前交易密码 |
| newPassword | - | String | 是 | 新交易密码 |

**认证方式**

> 继承父级

**响应示例**

* 成功(200)

```javascript
{
  "code": 200,
  "message": "交易密码修改成功",
  "data": null
}
```

* 失败(404)

```javascript
暂无数据
```

**Query**

## 忘记交易密码 - 验证并重置交易密码

> 创建人: 阿波罗

> 更新人: 阿波罗

> 创建时间: 2024-11-07 06:03:11

> 更新时间: 2025-01-06 03:34:43

```text
暂无描述
```

**接口状态**

> 开发中

**接口URL**

> https://api.luckybooms.com/api/user/codepaypasswordchange

| 环境  | URL |
| --- | --- |


**请求方式**

> POST

**Content-Type**

> form-data

**请求Body参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| newPassword | - | String | 是 | 新交易密码 |
| verificationCode | - | String | 是 | 验证码 |

**认证方式**

> 继承父级

**响应示例**

* 成功(200)

```javascript
{
  "code": 200,
  "message": "交易密码修改成功",
  "data": null
}
```

* 失败(404)

```javascript
暂无数据
```

**Query**

## 我的推荐

> 创建人: 阿波罗

> 更新人: 阿波罗

> 创建时间: 2024-11-07 04:13:23

> 更新时间: 2025-01-06 03:34:49

```text
暂无描述
```

**接口状态**

> 开发中

**接口URL**

> https://api.luckybooms.com/api/user/referral_data

| 环境  | URL |
| --- | --- |


**请求方式**

> GET

**Content-Type**

> none

**请求Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| token | e7c42b37facc656954acb2896b0d0954 | String | 是 | 最后存储token |

**认证方式**

> 继承父级

**响应示例**

* 成功(200)

```javascript
{
  "code": 200, // 状态码，200表示成功
  "message": "成功获取推荐数据", // 响应消息
  "data": {
    "stats": {
      "totalInvites": 100, // 总邀请人数
      "totalIncome": 1000.50, // 总收入
      "todayInvites": 5, // 今日邀请人数
      "todayIncome": 50.25, // 今日收入
      "monthlyInvites": 30, // 本月邀请人数
      "monthlyIncome": 300.75, // 本月收入
      "firstTimeInvites": 80, // 首次邀请人数
      "totalCommission": 800.40 // 累计佣金
    },
    "inviteInfo": {
      "inviteCode": "ABC123", // 邀请码
      "shareUrl": "https://example.com/invite/ABC123" // 分享邀请码URL
    }
  }
}

```

* 失败(404)

```javascript
暂无数据
```

**请求Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| token | e7c42b37facc656954acb2896b0d0954 | String | 是 | 最后存储token |

**Query**

## 获取历史金币明细

> 创建人: 阿波罗

> 更新人: 阿波罗

> 创建时间: 2024-11-07 04:14:31

> 更新时间: 2025-01-06 03:34:54

```text
暂无描述
```

**接口状态**

> 开发中

**接口URL**

> https://api.luckybooms.com/api/history/details?page=1&limit=10

| 环境  | URL |
| --- | --- |


**请求方式**

> POST

**Content-Type**

> none

**请求Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| token | e7c42b37facc656954acb2896b0d0954 | String | 是 | 最后存储Token |

**请求Query参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| page | 1 | String | 是 | - |
| limit | 10 | String | 是 | - |

**认证方式**

> 继承父级

**响应示例**

* 成功(200)

```javascript
{
  "code": 200,                      // 响应状态码，200表示请求成功
  "message": "成功获取金币明细",     // 响应消息，说明操作结果
  "data": [                         // 直接返回金币明细数组
    {
      "time": "2024-11-08 10:30:00",   // 交易时间，格式为 YYYY-MM-DD HH:mm:ss
      "amount": 1000,                  // 金币变动数量，正数表示增加，负数表示减少
      "balance": 5000,                 // 变动后的金币余额
      "type": "recharge",              // 交易类型
      "description": "充值获得金币"     // 交易描述
    },
    {
      "time": "2024-11-08 11:15:00",
      "amount": -500,
      "balance": 4500,
      "type": "bet",
      "description": "投注扣除金币"
    },
    {
      "time": "2024-11-08 12:00:00",
      "amount": 1500,
      "balance": 6000,
      "type": "win",
      "description": "投注获胜奖励"
    },
    {
      "time": "2024-11-08 14:30:00",
      "amount": -3000,
      "balance": 3000,
      "type": "withdraw",
      "description": "提现扣除金币"
    },
    {
      "time": "2024-11-08 16:00:00",
      "amount": 200,
      "balance": 3200,
      "type": "system",
      "description": "系统赠送金币"
    }
  ],
  "pagination": {                   // 分页信息
    "currentPage": 1,               // 当前页码
    "pageSize": 20,                 // 每页显示的记录数
    "totalPages": 5,                // 总页数
    "totalRecords": 100             // 总记录数
  }
}


```

* 失败(404)

```javascript
暂无数据
```

**请求Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| token | e7c42b37facc656954acb2896b0d0954 | String | 是 | 最后存储Token |

**Query**

## 获取历史投注

> 创建人: 阿波罗

> 更新人: 阿波罗

> 创建时间: 2024-11-08 09:38:37

> 更新时间: 2025-01-06 03:34:58

```text
暂无描述
```

**接口状态**

> 开发中

**接口URL**

> https://api.luckybooms.com/api/history/game_list?page=1&limit=10

| 环境  | URL |
| --- | --- |


**请求方式**

> POST

**Content-Type**

> none

**请求Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| token | b59a1c1690af4fc368d665823d4f95d5 | String | 是 | 最后存储Token |

**请求Query参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| page | 1 | String | 是 | - |
| limit | 10 | String | 是 | - |

**认证方式**

> 继承父级

**响应示例**

* 成功(200)

```javascript
状态在全局配置这里拿：
// 通用配置
"common": {
  // 状态文本
  "status": {
    "processing": "处理中", // 处理中状态
    "success": "成功", // 成功状态
    "failed": "失败", // 失败状态
    "pending": "待审核", // 待审核状态
    "win": "胜利", // 胜利状态
    "lose": "败" // 失败状态
  },
  // 图标配置
  "icons": {
    "victory": "https://example.com/icons/victory.png", // 胜利图标
    "defeat": "https://example.com/icons/defeat.png", // 失败图标
  },
 {
  "code": 200,                      // 响应状态码，200表示请求成功
  "message": "成功获取投注历史",     // 响应消息，说明操作结果
  "data": [                         // 直接返回投注历史数组
    {
      "time": "2024-11-06 20:30:00", // 投注时间，格式为 YYYY-MM-DD HH:mm:ss
      "amount": 100.00,              // 投注金额，单位为元
      "status": "win",               // 投注结果，"win"表示胜利，对应全局配置中的状态
      "icon": "victory"              // 使用的图标，对应全局配置中的图标
    },
    {
      "time": "2024-11-06 19:15:00", // 另一次投注的时间
      "amount": 50.00,               // 投注金额
      "status": "lose",              // 投注结果，"lose"表示失败
      "icon": "defeat"               // 失败对应的图标
    },
    {
      "time": "2024-11-06 18:00:00", // 第三次投注的时间
      "amount": 200.00,              // 投注金额
      "status": "win",               // 投注结果
      "icon": "victory"              // 胜利对应的图标
    }
  ]
}

```

* 失败(404)

```javascript
暂无数据
```

**请求Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| token | b59a1c1690af4fc368d665823d4f95d5 | String | 是 | 最后存储Token |

**Query**

## 获取历史充值

> 创建人: 阿波罗

> 更新人: 阿波罗

> 创建时间: 2024-11-08 09:38:41

> 更新时间: 2025-01-06 03:35:03

```text
暂无描述
```

**接口状态**

> 开发中

**接口URL**

> https://api.luckybooms.com/api/history/Recharge_list?page=1&limit=10

| 环境  | URL |
| --- | --- |


**请求方式**

> POST

**Content-Type**

> none

**请求Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| token | e7c42b37facc656954acb2896b0d0954 | String | 是 | 最后存储Token |

**请求Query参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| page | 1 | String | 是 | - |
| limit | 10 | String | 是 | - |

**认证方式**

> 继承父级

**响应示例**

* 成功(200)

```javascript
状态在全局配置这里拿：
// 通用配置
"common": {
  // 状态文本
  "status": {
    "processing": "处理中", // 处理中状态
    "success": "成功", // 成功状态
    "failed": "失败", // 失败状态
    "pending": "待审核", // 待审核状态
    "win": "胜利", // 胜利状态
    "lose": "败" // 失败状态
  },
  // 图标配置
  "icons": {
    "victory": "https://example.com/icons/victory.png", // 胜利图标
    "defeat": "https://example.com/icons/defeat.png", // 失败图标
  },
  {
  "code": 200,                      // 响应状态码，200表示请求成功
  "message": "成功获取充值历史",     // 响应消息，说明操作结果
  "data": [                         // 直接返回充值历史数组
    {
      "time": "2024-11-06 17:45:00", // 充值时间，格式为 YYYY-MM-DD HH:mm:ss
      "amount": 500.00,              // 充值金额，单位为元
      "status": "success"            // 充值状态，"success"表示充值成功，对应全局配置中的状态
    },
    {
      "time": "2024-11-06 16:30:00", // 另一次充值的时间
      "amount": 200.00,              // 充值金额
      "status": "processing"         // 充值状态，"processing"表示正在处理中
    },
    {
      "time": "2024-11-06 15:00:00", // 第三次充值的时间
      "amount": 1000.00,             // 充值金额
      "status": "success"            // 充值状态
    }
  ]
}

```

* 失败(404)

```javascript
暂无数据
```

**请求Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| token | e7c42b37facc656954acb2896b0d0954 | String | 是 | 最后存储Token |

**Query**

## 获取历史提现

> 创建人: 阿波罗

> 更新人: 阿波罗

> 创建时间: 2024-11-08 09:38:45

> 更新时间: 2025-01-06 03:35:07

```text
暂无描述
```

**接口状态**

> 开发中

**接口URL**

> https://api.luckybooms.com/api/history/Withdrawal_list?page=1&limit=10

| 环境  | URL |
| --- | --- |


**请求方式**

> POST

**Content-Type**

> none

**请求Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| token | e7c42b37facc656954acb2896b0d0954 | String | 是 | 最后存储Token |

**请求Query参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| page | 1 | String | 是 | - |
| limit | 10 | String | 是 | - |

**认证方式**

> 继承父级

**响应示例**

* 成功(200)

```javascript
状态在全局配置这里拿：
// 通用配置
"common": {
  // 状态文本
  "status": {
    "processing": "处理中", // 处理中状态
    "success": "成功", // 成功状态
    "failed": "失败", // 失败状态
    "pending": "待审核", // 待审核状态
    "win": "胜利", // 胜利状态
    "lose": "败" // 失败状态
  },
  // 图标配置
  "icons": {
    "victory": "https://example.com/icons/victory.png", // 胜利图标
    "defeat": "https://example.com/icons/defeat.png", // 失败图标
  },
  {
  "code": 200,                      // 响应状态码，200表示请求成功
  "message": "成功获取提现历史",     // 响应消息，说明操作结果
  "data": [                         
    {
      "time": "2024-11-06 14:30:00", // 提现申请时间，格式为 YYYY-MM-DD HH:mm:ss
      "amount": 300.00,              // 提现金额，单位为元
      "status": "success",           // 提现状态，"success"表示提现成功，对应全局配置中的状态
      "coinDeducted": 3000           // 扣除的游戏币数量
    },
    {
      "time": "2024-11-06 13:00:00", // 另一次提现的申请时间
      "amount": 500.00,              // 提现金额
      "status": "pending",           // 提现状态，"pending"表示等待审核
      "coinDeducted": 5000           // 扣除的游戏币数量
    },
    {
      "time": "2024-11-06 11:45:00", // 第三次提现的申请时间
      "amount": 200.00,              // 提现金额
      "status": "failed",            // 提现状态，"failed"表示提现失败
      "coinDeducted": 2000           // 扣除的游戏币数量（可能会在失败后退回）
    }
  ]
}

```

* 失败(404)

```javascript
暂无数据
```

**请求Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| token | e7c42b37facc656954acb2896b0d0954 | String | 是 | 最后存储Token |

**Query**

## 获取充值方式列表

> 创建人: 阿波罗

> 更新人: 阿波罗

> 创建时间: 2024-11-16 08:22:09

> 更新时间: 2024-11-16 08:23:12

```text
暂无描述
```

**接口状态**

> 开发中

**接口URL**

> /api/v1/payment-methods 

| 环境  | URL |
| --- | --- |


**请求方式**

> GET

**Content-Type**

> none

**请求Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| token | - | String | 是 | - |

**认证方式**

> 继承父级

**响应示例**

* 成功(200)

```javascript
{
  "code": 200,          // 响应状态码
  "message": "success", // 响应消息
  "data": {
    "defaultMethod": "CREDIT_CARD", // 默认支付方式
    "paymentMethods": [
      {
        "id": "CREDIT_CARD",        // 支付方式唯一标识
        "name": "信用卡支付",       // 支付方式名称
        "icon": "https://example.com/icons/credit-card.png", // 图标URL
        "type": "GLOBAL",          // GLOBAL-全球通用 CN-中国 US-美国 等
        "status": "ENABLED",       // ENABLED-启用 DISABLED-禁用
        "currencies": ["USD", "CNY", "EUR"],    // 支持的货币类型
        "minAmount": 1.00,         // 最小支付金额
        "maxAmount": 50000.00,     // 最大支付金额
        "fee": 3.00,               // 手续费(百分比)
        "sort": 1                  // 排序号
      },
      {
        "id": "ALIPAY",
        "name": "支付宝",
        "icon": "https://example.com/icons/alipay.png",
        "type": "CN",
        "status": "ENABLED",
        "currencies": ["CNY", "USD"],
        "minAmount": 0.01,
        "maxAmount": 100000.00,
        "fee": 0,
        "sort": 2
      },
      {
        "id": "WECHAT_PAY",
        "name": "微信支付",
        "icon": "https://example.com/icons/wechat.png",
        "type": "CN",
        "status": "ENABLED",
        "currencies": ["CNY"],
        "minAmount": 0.01,
        "maxAmount": 100000.00,
        "fee": 0,
        "sort": 3
      }
    ]
  }
}

```

* 失败(404)

```javascript
暂无数据
```

**请求Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| token | - | String | 是 | - |

**Query**

## 获取充值方式列表

> 创建人: 快乐——sdf

> 更新人: 阿波罗

> 创建时间: 2024-11-16 07:07:51

> 更新时间: 2025-01-06 03:35:21

```text
暂无描述
```

**接口状态**

> 开发中

**接口URL**

> https://api.luckybooms.com/api/recharge/submit 

| 环境  | URL |
| --- | --- |


**请求方式**

> POST

**Content-Type**

> none

**认证方式**

> 继承父级

**响应示例**

* 成功(200)

```javascript
{
  "rechargeResponse": {
    "requestId": "RC987654321", // 充值请求的唯一标识符
    "userId": "123456", // 用户ID
    "methodId": "alipay", // 充值方式ID
    "amount": {
      "currency": "CNY", // 货币类型
      "value": 1000 // 充值金额（人民币）
    },
    "coinsToReceive": 10000, // 将获得的金币数量
    "status": "pending", // 充值状态：pending（处理中）, completed（已完成）, failed（失败）
    "createdAt": "2024-11-08T15:30:00+08:00", // 充值请求创建时间
    "paymentInstructions": { // 支付说明
      "qrCodeUrl": "https://example.com/alipay_qr_specific.png", // 支付二维码URL
      "expiresAt": "2024-11-08T16:30:00+08:00" // 二维码过期时间
    },
    "remarks": "首次充值", // 备注
    "message": "充值请求已提交，请在30分钟内完成支付。" // 提示信息
  }
}

```

* 失败(404)

```javascript
暂无数据
```

**Query**

## 提交充值

> 创建人: 阿波罗

> 更新人: 阿波罗

> 创建时间: 2024-11-08 10:15:36

> 更新时间: 2025-01-06 03:35:27

```text
暂无描述
```

**接口状态**

> 开发中

**接口URL**

> https://api.luckybooms.com/api/recharge/submit 

| 环境  | URL |
| --- | --- |


**请求方式**

> POST

**Content-Type**

> none

**认证方式**

> 继承父级

**响应示例**

* 成功(200)

```javascript
{
  "rechargeResponse": {
    "requestId": "RC987654321", // 充值请求的唯一标识符
    "userId": "123456", // 用户ID
    "methodId": "alipay", // 充值方式ID
    "amount": {
      "currency": "CNY", // 货币类型
      "value": 1000 // 充值金额（人民币）
    },
    "coinsToReceive": 10000, // 将获得的金币数量
    "status": "pending", // 充值状态：pending（处理中）, completed（已完成）, failed（失败）
    "createdAt": "2024-11-08T15:30:00+08:00", // 充值请求创建时间
    "paymentInstructions": { // 支付说明
      "qrCodeUrl": "https://example.com/alipay_qr_specific.png", // 支付二维码URL
      "expiresAt": "2024-11-08T16:30:00+08:00" // 二维码过期时间
    },
    "remarks": "首次充值", // 备注
    "message": "充值请求已提交，请在30分钟内完成支付。" // 提示信息
  }
}

```

* 失败(404)

```javascript
暂无数据
```

**Query**

# 充值提现

> 创建人: 快乐——sdf

> 更新人: 快乐——sdf

> 创建时间: 2025-02-18 05:53:07

> 更新时间: 2025-02-18 05:53:11

```text
暂无描述
```

**目录Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| 暂无参数 |

**目录Query参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| 暂无参数 |

**目录Body参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| 暂无参数 |

**目录认证信息**

> 继承父级

**Query**

## 获取支付方式列表

> 创建人: 快乐——sdf

> 更新人: 快乐——sdf

> 创建时间: 2025-02-17 08:20:28

> 更新时间: 2025-02-18 05:53:59

```text
暂无描述
```

**接口状态**

> 开发中

**接口URL**

> https://api.luckybooms.com/api/Wallet/paymentMethods

| 环境  | URL |
| --- | --- |


**请求方式**

> GET

**Content-Type**

> none

**认证方式**

> 继承父级

**响应示例**

* 成功(200)

```javascript
{
    "code": 200,
    "data": [
        {
            "code": "tp_wallet",
            "name": "TP钱包",
            "icon": "\/static\/images\/tp-wallet.png"
        },
        {
            "code": "bank",
            "name": "银行卡",
            "icon": "\/static\/images\/bank.png"
        }
    ]
}
```

* 失败(404)

```javascript
暂无数据
```

**Query**

## 获取充值地址

> 创建人: 快乐——sdf

> 更新人: 阿波罗

> 创建时间: 2025-02-18 05:50:29

> 更新时间: 2025-02-18 05:57:24

```text
暂无描述
```

**接口状态**

> 开发中

**接口URL**

> https://api.luckybooms.com/api/Wallet/getRechargeAddress

| 环境  | URL |
| --- | --- |


**请求方式**

> GET

**Content-Type**

> none

**认证方式**

> 继承父级

**响应示例**

* 成功(200)

```javascript
暂无数据
```

* 失败(404)

```javascript
暂无数据
```

**Query**

## 创建充值订单

> 创建人: 快乐——sdf

> 更新人: 阿波罗

> 创建时间: 2025-02-17 08:22:59

> 更新时间: 2025-02-18 05:54:17

```text
暂无描述
```

**接口状态**

> 开发中

**接口URL**

> https://api.luckybooms.com/api/Wallet/recharge

| 环境  | URL |
| --- | --- |


**请求方式**

> POST

**Content-Type**

> json

**请求Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| token | 2f6128bbc2ad61e2465dca9271658c86 | String | 是 | - |

**请求Body参数**

```javascript
{
	"hash": "tp_wallet",
	"amount": 1
}
```

**认证方式**

> 继承父级

**响应示例**

* 成功(200)

```javascript
{
    "code": 200,
    "data": {
        "params": "eyJwcm90b2NvbCI6IlRva2VuUG9ja2V0IiwidmVyc2lvbiI6IjEuMCIsImRhcHBOYW1lIjpudWxsLCJkYXBwSWNvbiI6IlwvbG9nby5wbmciLCJjaGFpbiI6ImV0aCIsImFjdGlvbiI6InRyYW5zZmVyIiwidG8iOiJUVG1HOVZLWkVvSDdGU0FXazU0SldpSGN2TjRKaGtHcXloIiwiYW1vdW50IjoiODkiLCJwcmVjaXNpb24iOjE4LCJzeW1ib2wiOiJVU0RUIiwiY29udHJhY3QiOiJUUjdOSHFqZUtReEdUQ2k4cThaWTRwTDhvdFN6Z2pMajZ0IiwiZGVzYyI6Ilx1NTE0NVx1NTAzYyIsIm9yZGVySWQiOiIyMDI1MDIxNzA4Mjc1NDEzMzEiLCJjYWxsYmFja1VybCI6IlwvYXBpXC93YWxsZXRcL2NhbGxiYWNrXC90cCJ9",
        "deeplink": "tpoutside:\/\/pull.activity?param=eyJwcm90b2NvbCI6IlRva2VuUG9ja2V0IiwidmVyc2lvbiI6IjEuMCIsImRhcHBOYW1lIjpudWxsLCJkYXBwSWNvbiI6IlwvbG9nby5wbmciLCJjaGFpbiI6ImV0aCIsImFjdGlvbiI6InRyYW5zZmVyIiwidG8iOiJUVG1HOVZLWkVvSDdGU0FXazU0SldpSGN2TjRKaGtHcXloIiwiYW1vdW50IjoiODkiLCJwcmVjaXNpb24iOjE4LCJzeW1ib2wiOiJVU0RUIiwiY29udHJhY3QiOiJUUjdOSHFqZUtReEdUQ2k4cThaWTRwTDhvdFN6Z2pMajZ0IiwiZGVzYyI6Ilx1NTE0NVx1NTAzYyIsIm9yZGVySWQiOiIyMDI1MDIxNzA4Mjc1NDEzMzEiLCJjYWxsYmFja1VybCI6IlwvYXBpXC93YWxsZXRcL2NhbGxiYWNrXC90cCJ9"
    }
}
```

* 失败(404)

```javascript
暂无数据
```

**请求Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| token | 2f6128bbc2ad61e2465dca9271658c86 | String | 是 | - |

**Query**

## 获取充值记录

> 创建人: 快乐——sdf

> 更新人: 快乐——sdf

> 创建时间: 2025-02-17 08:35:10

> 更新时间: 2025-02-18 05:53:51

```text
暂无描述
```

**接口状态**

> 开发中

**接口URL**

> https://api.luckybooms.com/api/Wallet/rechargeLogs

| 环境  | URL |
| --- | --- |


**请求方式**

> GET

**Content-Type**

> json

**请求Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| token | - | String | 是 | - |

**请求Body参数**

```javascript
{
	"page": "1",
	"limit": "10"
}
```

**认证方式**

> 继承父级

**响应示例**

* 成功(200)

```javascript
暂无数据
```

* 失败(404)

```javascript
暂无数据
```

**请求Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| token | - | String | 是 | - |

**Query**

## 获取提现方式列表

> 创建人: 快乐——sdf

> 更新人: 快乐——sdf

> 创建时间: 2025-02-17 08:22:16

> 更新时间: 2025-02-18 05:54:02

```text
暂无描述
```

**接口状态**

> 开发中

**接口URL**

> https://api.luckybooms.com/api/Wallet/withdrawMethods

| 环境  | URL |
| --- | --- |


**请求方式**

> GET

**Content-Type**

> none

**认证方式**

> 继承父级

**响应示例**

* 成功(200)

```javascript
{
    "code": 200,
    "data": [
        {
            "code": "bank",
            "name": "银行卡",
            "icon": "\/static\/images\/bank.png",
            "min_amount": 100,
            "max_amount": 50000
        },
        {
            "code": "tp_wallet",
            "name": "TP钱包",
            "icon": "\/static\/images\/tp-wallet.png",
            "min_amount": 10,
            "max_amount": 100000
        }
    ]
}
```

* 失败(404)

```javascript
暂无数据
```

**Query**

## 提现申请

> 创建人: 快乐——sdf

> 更新人: 快乐——sdf

> 创建时间: 2025-02-17 08:30:07

> 更新时间: 2025-02-18 05:53:53

```text
暂无描述
```

**接口状态**

> 开发中

**接口URL**

> https://api.luckybooms.com/api/Wallet/withdraw

| 环境  | URL |
| --- | --- |


**请求方式**

> POST

**Content-Type**

> json

**请求Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| token | - | String | 是 | - |

**请求Body参数**

```javascript
{
	"amount": 95,
	"method": "",
	"account": "",
	"name ": ""
}
```

**认证方式**

> 继承父级

**响应示例**

* 成功(200)

```javascript
暂无数据
```

* 失败(404)

```javascript
暂无数据
```

**请求Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| token | - | String | 是 | - |

**Query**

# VIP会员主页面

> 创建人: 阿波罗

> 更新人: 快乐——sdf

> 创建时间: 2024-11-07 08:37:13

> 更新时间: 2025-02-18 05:53:13

```text
暂无描述
```

**接口状态**

> 开发中

**接口URL**

> https://api.luckybooms.com/api/user/vip_center

| 环境  | URL |
| --- | --- |


**请求方式**

> GET

**Content-Type**

> form-data

**请求Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| token | c1987a11d2441be602917a880598e630 | String | 是 | 最后存储的token |

**认证方式**

> 继承父级

**响应示例**

* 成功(200)

```javascript
{
  "code":200,
  "massage":"123",
  "data": { // VIP中心主对象
    "memberInfo": { // 会员信息
      "level": 3, // 当前VIP等级
      "levelicon": "vip3icon", //当前VIP图标，通用图标获取url
      "nextlevel": 4, // 下一个VIP等级,如果已经是最高等级的情况下则反回“max”
      "nextlevelicon": "vip4icon", //下一个VIP等级图标,通用图标获取url
      "currentAccumulatedBet": 50000, // 当前累计投注额
      "nextLevelRequiredBet": 100000, // 升级到下一等级所需的投注额，如果已经是最高等级的情况下则反回“max”
      "currentRechargeAmount": 10000, // 当前充值金额
      "nextLevelRequiredRecharge": 20000, // 升级到下一等级所需的充值金额，如果已经是最高等级的情况下则反回“max”
      "daily_amount": 100, //该等级每日奖金金额
      "weekly_amount": 500, //该等级每周奖金金额
      "monthly_amount": 999 //该等级每月奖金金额
    },
    "bonuses": { // 奖金信息
      "daily": { // 每日奖金
        "nextClaimTime": null // 下次可领取时间（null表示当前可领取）
      },
      "weekly": { // 每周奖金
        "nextClaimTime": "2024-11-11T00:00:00+08:00" // 下次可领取时间（null表示当前可领取）
      },
      "monthly": { // 每月奖金
        "nextClaimTime": "2024-12-01T00:00:00+08:00" // 下次可领取时间（null表示当前可领取）
      }
    },
    "countryCode": "CN" // 当前用户的国家代码
  }
}
```

* 失败(404)

```javascript
暂无数据
```

**请求Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| token | c1987a11d2441be602917a880598e630 | String | 是 | 最后存储的token |

**Query**

# 奖金领取接口

> 创建人: 阿波罗

> 更新人: 阿波罗

> 创建时间: 2024-11-07 09:15:32

> 更新时间: 2024-11-21 22:03:32

```text
暂无描述
```

**接口状态**

> 开发中

**接口URL**

> https://api.luckybooms.com/api/v1/bonuses/claim

| 环境  | URL |
| --- | --- |


**请求方式**

> POST

**Content-Type**

> form-data

**请求Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| token | - | String | 是 | - |

**请求Body参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| bonusType | daily | String | 是 | daily；//每日奖金   weekly ； //每周奖金   monthly；//每月奖金 |

**认证方式**

> 继承父级

**响应示例**

* 成功(200)

```javascript
{
  "code": 200, // 是否成功领取
  "message": "string", // 提示信息
  "data": {
    "claimedCoins": number, // 成功领取的金币
    "newCoinBalance": number, // 领取后最新金币余额
    "nextClaimTime": "string" // 下次可领取时间，ISO 8601格式
  }
}
```

* 失败(404)

```javascript
暂无数据
```

**请求Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| token | - | String | 是 | - |

**Query**

# 获取登录注册页配置

> 创建人: 阿波罗

> 更新人: 阿波罗

> 创建时间: 2024-11-17 17:07:27

> 更新时间: 2024-11-21 22:03:47

```text
暂无描述
```

**接口状态**

> 开发中

**接口URL**

> https://api.luckybooms.com/api/config/globalConfig 

| 环境  | URL |
| --- | --- |


**请求方式**

> GET

**Content-Type**

> none

**认证方式**

> 继承父级

**响应示例**

* 成功(200)

```javascript
{
  "ZH": { // 中文语言配置
    "basic": { // 基础配置
      "languagecode": "zh", // 语言代码
      "nativeName": "中国", // 本地名称
      "flagUrl": "https://cdn.example.com/flags/cn.png", // 国旗图片地址
      "phoneCode": "86", // 电话区号
      "countryCode": "CN", // 国家代码
      "countryName": "China", // 英文国家名
      "chineseName": "中国", // 中文国家名
      "currencyCode": "CNY", // 货币代码
      "currencySymbol": "¥" // 货币符号
    },
    
    "authPages": { // 认证页面配置
      "register": { // 注册页面
        "logo": {
          "registerLogo": "https://example.com/reg-logo.png" // 注册页面logo
        },
        "emailPlaceholder": "请输入您的邮箱", // 邮箱输入框提示
        "passwordPlaceholder": "请输入您的密码", // 密码输入框提示
        "confirmPasswordPlaceholder": "请再次确认密码", // 确认密码输入框提示
        "notMatch": "两次输入的密码不一致", // 密码不匹配提示
        "phonePlaceholder": "请输入您的手机号", // 手机号输入框提示
        "phoneWithCountry": { // 带国家代码的手机号输入
          "prefix": "+86", // 国家区号
          "flag": "path/to/flag.png", // 国旗图标
          "placeholder": "请输入您的手机号" // 输入框提示
        },
        "inviteCodePlaceholder": "请输入您的邀请码", // 邀请码输入框提示
        "registerButton": "立即注册", // 注册按钮文本
        "hasAccount": "已经有账户？", // 已有账户提示
        "loginNow": "立即登录" // 登录链接文本
      },
      "login": { // 登录页面
        "logo": {
          "loginLogo": "https://example.com/login-logo.png" // 登录页面logo
        },
        "usernamePlaceholder": "请输入您的用户名/邮箱", // 用户名输入框提示
        "passwordPlaceholder": "请输入您的密码", // 密码输入框提示
        "rememberMe": "记住用户名/密码", // 记住密码选项
        "forgotPassword": "忘记密码？", // 忘记密码链接
        "loginButton": "登录", // 登录按钮文本
        "registerButton": "注册" // 注册按钮文本
      },
      "forgotPassword": { // 忘记密码页面
        "logo": {
          "mainLogo": "https://example.com/main-logo.png" // 主logo
        },
        "emailPlaceholder": "请输入您的邮箱", // 邮箱输入框提示
        "codePlaceholder": "请输入验证码", // 验证码输入框提示
        "getCode": "获取验证码", // 获取验证码按钮文本
        "passwordPlaceholder": "请输入密码", // 密码输入框提示
        "confirmPasswordPlaceholder": "请再次输入密码", // 确认密码输入框提示
        "verificationCode": { // 验证码相关配置
          "placeholder": "请输入验证码", // 验证码输入框提示
          "getButton": "获取验证码", // 获取验证码按钮文本
          "countdown": "{time}秒后重新获取", // 倒计时文本
          "resend": "重新发送", // 重新发送按钮文本
          "tips": "验证码已发送至您的手机", // 发送成功提示
          "error": "验证码错误" // 验证码错误提示
        }
      }
    }
  }
}

```

* 失败(404)

```javascript
暂无数据
```

**Query**

# 获取提现记录

> 创建人: 快乐——sdf

> 更新人: 快乐——sdf

> 创建时间: 2025-02-17 08:33:30

> 更新时间: 2025-02-17 08:34:59

```text
暂无描述
```

**接口状态**

> 开发中

**接口URL**

> https://api.luckybooms.com/api/Wallet/withdrawLogs

| 环境  | URL |
| --- | --- |


**请求方式**

> GET

**Content-Type**

> json

**请求Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| token | - | String | 是 | - |

**请求Body参数**

```javascript
{
	"page": "1",
	"limit": "10"
}
```

**认证方式**

> 继承父级

**响应示例**

* 成功(200)

```javascript
暂无数据
```

* 失败(404)

```javascript
暂无数据
```

**请求Header参数**

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| token | - | String | 是 | - |

**Query**

# 查询哈希

> 创建人: 快乐——sdf

> 更新人: 阿波罗

> 创建时间: 2025-02-18 04:38:52

> 更新时间: 2025-02-19 22:26:38

```text
暂无描述
```

**接口状态**

> 开发中

**接口URL**

> https://api.luckybooms.com/api/Wallet/getTransactionDetails

| 环境  | URL |
| --- | --- |


**请求方式**

> GET

**Content-Type**

> json

**请求Body参数**

```javascript
{
	"hash": "adcde426d269da6220a4109d54d0c6b3de95249762435d9a8eb75c2dd34f603b"
}
```

**认证方式**

> 继承父级

**响应示例**

* 成功(200)

```javascript
暂无数据
```

* 失败(404)

```javascript
暂无数据
```

**Query**
