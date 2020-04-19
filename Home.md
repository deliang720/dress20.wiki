### 接口文档

#### 1.登录接口

url：api/member/connect/login?mobile=12563458&code=481934

请求方式：GET

请求参数：

| 参数名 | 类型   | 描述   |
| ------ | ------ | ------ |
| mobile | String | 手机号 |
| code   | Int    | 验证码 |

返回参数：

```json
{
    "status": "200",
    "code": "0",
    "msg": "登录成功",
    "data": {
        "vipCardNo": "1586016163",  //会员Id
        "authKey": "lXRlprgx023iudsyu3J-qifjH4MfGxox"  //登录认证码
    }
}
```



#### 2.发送验证码

url：api/member/connect/send-sms?mobile=1256245865

请求方式：GET

请求参数：

| 参数名 | 类型   | 描述   |
| ------ | ------ | ------ |
| mobile | String | 手机号 |

返回参数：

```json
{
    "status": "200",
    "code": "0",
    "msg": "发送成功",
    "data": {
        "code": 923798 //验证码
    }
}
```

#### 3.获取类别列表

url：api/goods/goods/dish-type?auth_key=lXRlprgx023iudsyu3J-qifjH4MfGxox&vipNo=1586016163

请求方式：GET

请求参数：

| 参数名   | 类型   | 描述   |
| -------- | ------ | ------ |
| auth_key | String | 认证码 |
| vipNo    | String | 会员id |

返回参数：

| 参数名        | 类型   | 描述     |
| ------------- | ------ | -------- |
| SHOPNO        | String | 店铺id   |
| DISHTYPENAMEC | String | 中文名称 |
| DISHTYPENAMEE | String | 英文名称 |
| DISHTYPENO    | String | 类别Id   |

样例：

```json
{
    "status": "200",
    "code": "0",
    "msg": "success",
    "data": [
        {
            "SHOPNO": "SHOP01",
            "DISHTYPENAMEC": "小炒", 
            "DISHTYPENAMEE": "xiaocao", 
            "DELFLG": "0",
            "CREATEDATE": "2020-03-22 16:00:12.000",
            "UPDATEDATE": "2020-03-22 16:58:10.000",
            "DISHTYPENO": "159",
            "SERIALNO": "0"
        },
        {
            "SHOPNO": "SHOP01",
            "DISHTYPENAMEC": "热菜",
            "DISHTYPENAMEE": "recai",
            "DELFLG": "0",
            "CREATEDATE": "2020-03-22 16:56:20.000",
            "UPDATEDATE": "2020-03-22 16:57:55.000",
            "DISHTYPENO": "161",
            "SERIALNO": "0"
        }
    ]
}
```

#### 4.获取商品列表

url：api/goods/goods/dish-list?auth_key=lXRlprgx023iudsyu3J-qifjH4MfGxox&vipNo=1586016163&typeId=161

请求方式：GET

请求参数：

| 参数名   | 类型   | 描述   |
| -------- | ------ | ------ |
| auth_key | String | 认证码 |
| vipNo    | String | 会员id |
| typeId   | Int    | 类别Id |

返回参数：

| 参数名          | 类型   | 描述                    |
| --------------- | ------ | ----------------------- |
| SHOPNO          | String | 店铺id                  |
| DISHNAMEC       | String | 中文名称                |
| DISHNAMEE       | String | 英文名称                |
| DISHNO          | String | 商品Id                  |
| DISHIMAGEPATH   | String | 图片url                 |
| PRICE           | Double | 价格                    |
| SPECIFICATIONID | String | 规格Id （多个逗号分隔） |
| type            | Array  | 所属类别信息            |

样例：

```json
{
    "status": "200",
    "code": "0",
    "msg": "success",
    "data": [
        {
            "SHOPNO": "SHOP01",
            "DISHNAMEC": "撒旦发射点",
            "DISHNAMEE": "sadfsadf",
            "TAXRATENO": null,
            "DISHIMAGEPATH": "/data/upload/avatar/20200323130922_259.jpg",
            "PRICE": "1251.00",
            "DISHTYPENO": "161",
            "SPECIFICATIONID": "344,346,347",
            "DELFLG": "0",
            "CREATEDATE": "2020-03-30 22:13:43.000",
            "UPDATEDATE": "2020-03-30 22:13:43.000",
            "DISHNO": "160",
            "ISHAVELIST": "0",
            "type": {
                "SHOPNO": "SHOP01",
                "DISHTYPENAMEC": "热菜",
                "DISHTYPENAMEE": "recai",
                "DELFLG": "0",
                "CREATEDATE": "2020-03-22 16:56:20.000",
                "UPDATEDATE": "2020-03-22 16:57:55.000",
                "DISHTYPENO": "161",
                "SERIALNO": "0"
            }
        }
    ]
}
```

#### 5.获取商品详情

url：api/goods/goods/dish-detail?auth_key=lXRlprgx023iudsyu3J-qifjH4MfGxox&vipNo=1586016163&dishNo=160

请求方式：GET

请求参数：

| 参数名   | 类型   | 描述   |
| -------- | ------ | ------ |
| auth_key | String | 认证码 |
| vipNo    | String | 会员id |
| dishNo   | Int    | 商品Id |

返回参数：

| 参数名          | 类型   | 描述                    |
| --------------- | ------ | ----------------------- |
| SHOPNO          | String | 店铺id                  |
| DISHNAMEC       | String | 中文名称                |
| DISHNAMEE       | String | 英文名称                |
| DISHNO          | String | 商品Id                  |
| DISHIMAGEPATH   | String | 图片url                 |
| PRICE           | Double | 价格                    |
| SPECIFICATIONID | String | 规格Id （多个逗号分隔） |
| type            | Array  | 所属类别信息            |
| specification   | Array  | 规格详情信息            |

样例：

```json
{
    "status": "200",
    "code": "0",
    "msg": "success",
    "data": {
        "SHOPNO": "SHOP01",
        "DISHNAMEC": "撒旦发射点",
        "DISHNAMEE": "sadfsadf",
        "TAXRATENO": null,
        "DISHIMAGEPATH": "/data/upload/avatar/20200323130922_259.jpg",
        "PRICE": "1251.00",
        "DISHTYPENO": "161",
        "SPECIFICATIONID": "344",
        "DELFLG": "0",
        "CREATEDATE": "2020-03-30 22:13:43.000",
        "UPDATEDATE": "2020-03-30 22:13:43.000",
        "DISHNO": "160",
        "ISHAVELIST": "0",
        "type": {
            "SHOPNO": "SHOP01",
            "DISHTYPENAMEC": "热菜",
            "DISHTYPENAMEE": "recai",
            "DELFLG": "0",
            "CREATEDATE": "2020-03-22 16:56:20.000",
            "UPDATEDATE": "2020-03-22 16:57:55.000",
            "DISHTYPENO": "161",
            "SERIALNO": "0"
        },
        "specification": [
            {
                "SHOPNO": "SHOP01",
                "SPECIFICATIONNAMEC": "阿斯顿发射点ds",
                "SPECIFICATIONNAMEE": "wewer",
                "MUSTSELFLG": "1",
                "SDFLG": "0",
                "CREATEDATE": "2020-03-26 14:08:43.000",
                "UPDATEDATE": "2020-03-26 16:51:53.000",
                "SPECIFICATIONNO": "344",
                "prop": [
                    {
                        "PROPERTYID": "369",
                        "SHOPNO": "SHOP01",
                        "SPECIFICATIONNO": "344",
                        "PROPERTYNAMEC": "为人情味为热热",
                        "PROPERTYNAMEE": "阿斯蒂芬",
                        "SPEPRICE": "52.00",
                        "CREATEDATE": "2020-03-26 16:48:34.000",
                        "UPDATEDATE": "2020-03-26 16:48:34.000"
                    },
                    {
                        "PROPERTYID": "370",
                        "SHOPNO": "SHOP01",
                        "SPECIFICATIONNO": "344",
                        "PROPERTYNAMEC": "阿斯蒂芬",
                        "PROPERTYNAMEE": "62",
                        "SPEPRICE": "20.00",
                        "CREATEDATE": "2020-03-26 16:50:36.000",
                        "UPDATEDATE": "2020-03-26 16:50:36.000"
                    }
                ]
            }
        ]
    }
}
```

#### 6.添加购物车

url：api/order/cart/add_cart?auth_key=lXRlprgx023iudsyu3J-qifjH4MfGxox&dishNo=161&vipNo=1586016163&specification=365,369&dishQty=2

请求方式：POST

请求参数：

| 参数名        | 类型   | 描述     |
| ------------- | ------ | -------- |
| auth_key      | String | 认证码   |
| vipNo         | String | 会员id   |
| dishNo        | Int    | 商品Id   |
| specification | String | 规格属性 |
| dishQty       | int    | 购买数量 |

返回参数：

样例：

```json
{
    "status": "200",
    "code": "0",
    "msg": "添加成功",
    "data": {
        "cart_id": true
    }
}
```

#### 6.购物车列表

url：api/order/cart/cart_list?auth_key=ZhLGawtiQS9ber5n7ikzEpncqCUgNE5K&vipNo=1586016163

请求方式：GET

请求参数：

| 参数名   | 类型   | 描述   |
| -------- | ------ | ------ |
| auth_key | String | 认证码 |
| vipNo    | String | 会员id |

返回参数：

样例：

```json
{
    "status": "200",
    "code": "0",
    "msg": "购物车列表",
    "data": {
        "result": [
            {
                "CARTNO": "4", //购物车id
                "VIPCARDNO": "1586016163",  //会员账号
                "SHOPNO": "SHOP01", //店铺id
                "DISHQTY": "2", //数量
                "DISHNO": "161",//商品id
                "SPECIFICATION": "365,369", //所选规格
                "DELFLG": "0",
                "CREATEDATE": "2020-04-05 12:57:28.000",
                "UPDATEDATE": "2020-04-05 12:57:28.000",
                "dishInfo": { //商品详情
                    "SHOPNO": "SHOP01",
                    "DISHNAMEC": "凉拌土豆丝", //中文名称
                    "DISHNAMEE": "liangbantoudousi", //英文名称
                    "TAXRATENO": null,
                    "DISHIMAGEPATH": "/data/upload/avatar/20200323131109_413.jpg",
                    "PRICE": "1251.00",//单价
                    "DISHTYPENO": "161",
                    "SPECIFICATIONID": "344,346,347",
                    "DELFLG": "0",
                    "CREATEDATE": "2020-03-30 21:16:24.000",
                    "UPDATEDATE": "2020-03-30 21:16:24.000",
                    "DISHNO": "161",
                    "ISHAVELIST": "1"
                },
                "propertys": [ //规格属性信息
                    {
                        "PROPERTYID": "365",
                        "SHOPNO": "SHOP01",
                        "SPECIFICATIONNO": "346",
                        "PROPERTYNAMEC": "购房计划",
                        "PROPERTYNAMEE": "62",
                        "SPEPRICE": "20.00",
                        "CREATEDATE": "2020-03-26 14:19:21.000",
                        "UPDATEDATE": "2020-03-26 14:19:21.000",
                        "speci": {
                            "SHOPNO": "SHOP01",
                            "SPECIFICATIONNAMEC": "阿斯顿发射点",
                            "SPECIFICATIONNAMEE": "asdfwer",
                            "MUSTSELFLG": "1",
                            "SDFLG": "0",
                            "CREATEDATE": "2020-03-26 14:19:21.000",
                            "UPDATEDATE": "2020-03-26 16:44:32.000",
                            "SPECIFICATIONNO": "346"
                        }
                    },
                    {
                        "PROPERTYID": "369",
                        "SHOPNO": "SHOP01",
                        "SPECIFICATIONNO": "344",
                        "PROPERTYNAMEC": "为人情味为热热",
                        "PROPERTYNAMEE": "阿斯蒂芬",
                        "SPEPRICE": "52.00",
                        "CREATEDATE": "2020-03-26 16:48:34.000",
                        "UPDATEDATE": "2020-03-26 16:48:34.000",
                        "speci": {
                            "SHOPNO": "SHOP01",
                            "SPECIFICATIONNAMEC": "阿斯顿发射点ds",
                            "SPECIFICATIONNAMEE": "wewer",
                            "MUSTSELFLG": "1",
                            "SDFLG": "0",
                            "CREATEDATE": "2020-03-26 14:08:43.000",
                            "UPDATEDATE": "2020-03-26 16:51:53.000",
                            "SPECIFICATIONNO": "344"
                        }
                    }
                ],
                "totalPrice": 2646   //总价
            }
        ],
        "total": 2646, //购物车总价
        "qtyCount": 2 //购物车数量
    }
}
```

#### 7.删除购物车

url：api/order/cart/delete_cart?auth_key=ZhLGawtiQS9ber5n7ikzEpncqCUgNE5K&vipNo=1586016163&cartNos=2

请求方式：GET

请求参数：

| 参数名   | 类型   | 描述                     |
| -------- | ------ | ------------------------ |
| auth_key | String | 认证码                   |
| vipNo    | String | 会员id                   |
| cartNos  | String | 购物车id（多的逗号分隔） |

返回参数：

样例：

```json
{
    "status": "200",
    "code": "0",
    "msg": "删除成功",
    "data": {
        "result": 1
    }
}
```

#### 8.编辑购物车

url：api/order/cart/edit_cart?auth_key=ZhLGawtiQS9ber5n7ikzEpncqCUgNE5K&vipNo=1586016163&cartNo=5&dishQty=3

请求方式：GET

请求参数：

| 参数名   | 类型   | 描述     |
| -------- | ------ | -------- |
| auth_key | String | 认证码   |
| vipNo    | String | 会员id   |
| cartNo   | String | 购物车id |
| dishQty  | int    | 购物数量 |

返回参数：

样例：

```json
{
    "status": "200",
    "code": "0",
    "msg": "修改成功",
    "data": []
}
```

#### 9.购物第一步（填写地址页面）

url：/api/order/buy/shipping?auth_key=ZhLGawtiQS9ber5n7ikzEpncqCUgNE5K&vipNo=1586016163&cartNos=5

请求方式：POST

请求参数：

| 参数名   | 类型   | 描述                 |
| -------- | ------ | -------------------- |
| auth_key | String | 认证码               |
| vipNo    | String | 会员id               |
| cartNos  | String | 购物车id（逗号分隔） |

返回参数：

样例：

```json
{
    "status": "200",
    "code": "0",
    "msg": "订单信息",
    "data": {
        "result": [
            {
                "CARTNO": "5",
                "VIPCARDNO": "1586016163",
                "SHOPNO": "SHOP01",
                "DISHQTY": "3",
                "DISHNO": "161",
                "SPECIFICATION": "365,369",
                "DELFLG": "0",
                "CREATEDATE": "2020-04-05 13:18:42.000",
                "UPDATEDATE": "2020-04-05 13:18:42.000",
                "dishInfo": {
                    "SHOPNO": "SHOP01",
                    "DISHNAMEC": "凉拌土豆丝",
                    "DISHNAMEE": "liangbantoudousi",
                    "TAXRATENO": null,
                    "DISHIMAGEPATH": "/data/upload/avatar/20200323131109_413.jpg",
                    "PRICE": "1251.00",
                    "DISHTYPENO": "161",
                    "SPECIFICATIONID": "344,346,347",
                    "DELFLG": "0",
                    "CREATEDATE": "2020-03-30 21:16:24.000",
                    "UPDATEDATE": "2020-03-30 21:16:24.000",
                    "DISHNO": "161",
                    "ISHAVELIST": "1"
                },
                "propertys": [
                    {
                        "PROPERTYID": "365",
                        "SHOPNO": "SHOP01",
                        "SPECIFICATIONNO": "346",
                        "PROPERTYNAMEC": "购房计划",
                        "PROPERTYNAMEE": "62",
                        "SPEPRICE": "20.00",
                        "CREATEDATE": "2020-03-26 14:19:21.000",
                        "UPDATEDATE": "2020-03-26 14:19:21.000",
                        "speci": {
                            "SHOPNO": "SHOP01",
                            "SPECIFICATIONNAMEC": "阿斯顿发射点",
                            "SPECIFICATIONNAMEE": "asdfwer",
                            "MUSTSELFLG": "1",
                            "SDFLG": "0",
                            "CREATEDATE": "2020-03-26 14:19:21.000",
                            "UPDATEDATE": "2020-03-26 16:44:32.000",
                            "SPECIFICATIONNO": "346"
                        }
                    },
                    {
                        "PROPERTYID": "369",
                        "SHOPNO": "SHOP01",
                        "SPECIFICATIONNO": "344",
                        "PROPERTYNAMEC": "为人情味为热热",
                        "PROPERTYNAMEE": "阿斯蒂芬",
                        "SPEPRICE": "52.00",
                        "CREATEDATE": "2020-03-26 16:48:34.000",
                        "UPDATEDATE": "2020-03-26 16:48:34.000",
                        "speci": {
                            "SHOPNO": "SHOP01",
                            "SPECIFICATIONNAMEC": "阿斯顿发射点ds",
                            "SPECIFICATIONNAMEE": "wewer",
                            "MUSTSELFLG": "1",
                            "SDFLG": "0",
                            "CREATEDATE": "2020-03-26 14:08:43.000",
                            "UPDATEDATE": "2020-03-26 16:51:53.000",
                            "SPECIFICATIONNO": "344"
                        }
                    }
                ],
                "totalPrice": 3969
            }
        ],
        "total": 3969,
        "qtyCount": 3
    }
}
```

#### 10.购物第二步（提交地址）

url：/api/order/buy/payment?auth_key=ZhLGawtiQS9ber5n7ikzEpncqCUgNE5K&vipNo=1586016163&shippingType=1&name=jack&telephone=26321548&address=徐汇区龙井街&remarks=少盐

请求方式：POST

请求参数：

| 参数名       | 类型   | 描述                 |
| ------------ | ------ | -------------------- |
| auth_key     | String | 认证码               |
| vipNo        | String | 会员id               |
| shippingType | String | 购物车id（逗号分隔） |
| name         | String | 收货人名称           |
| telephone    | String | 电话                 |
| address      | String | 地址                 |
| remarks      | String | 备注                 |

返回参数：

样例：

```json
{
    "status": "200",
    "code": "0",
    "msg": "订单信息",
    "data": {
        "total": 3969  // 订单总额
    }
}
```

#### 11.购物第三步（提交付款方式，生成订单）

url：/api/order/buy/create_order?auth_key=ZhLGawtiQS9ber5n7ikzEpncqCUgNE5K&vipNo=1586016163&payment=1

请求方式：POST

请求参数：

| 参数名   | 类型   | 描述     |
| -------- | ------ | -------- |
| auth_key | String | 认证码   |
| vipNo    | String | 会员id   |
| payment  | String | 支付方式 |

返回参数：

样例：

```json
{
    "status": "200",
    "code": "0",
    "msg": "下单成功",
    "data": []
}
```

#### 12.订单列表

url：/api/order/order/order_list?auth_key=JWNUYHVOpihPXujcVzpW9q_03-7kqYvs&vipNo=1586016163

请求方式：GET

请求参数：

| 参数名   | 类型   | 描述   |
| -------- | ------ | ------ |
| auth_key | String | 认证码 |
| vipNo    | String | 会员id |

返回参数：

样例：

```json
{
    "status": "200",
    "code": "0",
    "msg": "订单列表",
    "data": [
        {
            "SHOPNO": "SHOP01",
            "BILLTYPE": "等取",
            "TABLENO": null,
            "AREANO": null,
            "EMPLOYEENO": null,
            "CUSTOMERNAME": "jack",
            "CUSTOMERPHONE": "26321548",
            "CUSTOMERADDRESS": "徐汇区龙井街",
            "DISSTATE": "未接单",
            "PEOPLE": "1",
            "BILLSTATE": "未结算",
            "BILLWAY": "信用卡",
            "DISTIME": null,
            "AMOUNTCOUNT": "3969.00",
            "TOTALAMOUNT": null,
            "DISCOUNT": null,
            "INTEGRALTOCASH": null,
            "TAXES": null,
            "TIP": null,
            "DELFLG": "0",
            "CREATEDATE": "2020-04-05 14:22:23.000",
            "UPDATEDATE": "2020-04-05 14:22:23.000",
            "BILLNO": "1586067743",
            "ORIBILLNO": null,
            "SPLITFLG": "0",
            "id": null,
            "total_amount_cent": null,
            "VIPCARDNO": "1586016163"
        }
    ]
}
```

#### 13.订单详情

url：/api/order/order/get_order_info?auth_key=JWNUYHVOpihPXujcVzpW9q_03-7kqYvs&vipNo=1586016163&orderId=1586067743

请求方式：GET

请求参数：

| 参数名   | 类型   | 描述   |
| -------- | ------ | ------ |
| auth_key | String | 认证码 |
| vipNo    | String | 会员id |
| orderId  | String | 订单id |

返回参数：

样例：

```json
{
    "status": "200",
    "code": "0",
    "msg": "订单信息",
    "data": {
        "SHOPNO": "SHOP01",
        "BILLTYPE": "等取",
        "TABLENO": null,
        "AREANO": null,
        "EMPLOYEENO": null,
        "CUSTOMERNAME": "jack",
        "CUSTOMERPHONE": "26321548",
        "CUSTOMERADDRESS": "徐汇区龙井街",
        "DISSTATE": "未接单",
        "PEOPLE": "1",
        "BILLSTATE": "未结算",
        "BILLWAY": "信用卡",
        "DISTIME": null,
        "AMOUNTCOUNT": "3969.00",
        "TOTALAMOUNT": null,
        "DISCOUNT": null,
        "INTEGRALTOCASH": null,
        "TAXES": null,
        "TIP": null,
        "DELFLG": "0",
        "CREATEDATE": "2020-04-05 14:22:23.000",
        "UPDATEDATE": "2020-04-05 14:22:23.000",
        "BILLNO": "1586067743",
        "ORIBILLNO": null,
        "SPLITFLG": "0",
        "id": null,
        "total_amount_cent": null,
        "VIPCARDNO": "1586016163",
        "dishs": [
            {
                "BILLNO": "1586067743",
                "DISHNO": "161",
                "REMARK": "",
                "SPECIFICATIONS": "365,369",
                "DELFLG": null,
                "CREATEDATE": "2020-04-05 14:22:23.000",
                "UPDATEDATE": "2020-04-05 14:22:23.000",
                "DISHCOUNT": "3",
                "TAXES": ".00",
                "PRICE": "1251.00",
                "SEQ": "353",
                "SHOPNO": "SHOP01",
                "DISCOUNT": null,
                "dish": {
                    "SHOPNO": "SHOP01",
                    "DISHNAMEC": "凉拌土豆丝",
                    "DISHNAMEE": "liangbantoudousi",
                    "TAXRATENO": null,
                    "DISHIMAGEPATH": "/data/upload/avatar/20200323131109_413.jpg",
                    "PRICE": "1251.00",
                    "DISHTYPENO": "161",
                    "SPECIFICATIONID": "344,346,347",
                    "DELFLG": "0",
                    "CREATEDATE": "2020-03-30 21:16:24.000",
                    "UPDATEDATE": "2020-03-30 21:16:24.000",
                    "DISHNO": "161",
                    "ISHAVELIST": "1"
                }
            }
        ]
    }
}
```

#### 14.订单取消

url：/api/order/order/cancel?auth_key=JWNUYHVOpihPXujcVzpW9q_03-7kqYvs&vipNo=1586016163&orderId=1586067743&state=2

请求方式：GET

请求参数：

| 参数名   | 类型   | 描述     |
| -------- | ------ | -------- |
| auth_key | String | 认证码   |
| vipNo    | String | 会员id   |
| orderId  | String | 订单id   |
| state    | String | 订单状态 |

返回参数：

样例：

```json
{
    "status": "200",
    "code": "0",
    "msg": "操作成功",
    "data": true
}
```

#### 15.添加地址

url：/api/member/address/add?auth_key=JWNUYHVOpihPXujcVzpW9q_03-7kqYvs&vipNo=1586016163&NAME=邹昊&TELEPHONE=15102362456&ADDRESS=工农兵路22号

请求方式：POST

请求参数：

| 参数名    | 类型   | 描述     |
| --------- | ------ | -------- |
| auth_key  | String | 认证码   |
| vipNo     | String | 会员id   |
| NAME      | String | 收货名称 |
| TELEPHONE | String | 收货电话 |
| ADDRESS   | String | 收货地址 |

返回参数：

样例：

```json
{
    "status": "200",
    "code": "0",
    "msg": "添加成功",
    "data": []
}
```

#### 16.修改地址

url：/api/member/address/edit?auth_key=JWNUYHVOpihPXujcVzpW9q_03-7kqYvs&vipNo=1586016163&NAME=邹昊&TELEPHONE=15102362456&ADDRESS=工农兵路22号1&address_id=1

请求方式：POST

请求参数：

| 参数名     | 类型   | 描述     |
| ---------- | ------ | -------- |
| auth_key   | String | 认证码   |
| vipNo      | String | 会员id   |
| NAME       | String | 收货名称 |
| TELEPHONE  | String | 收货电话 |
| ADDRESS    | String | 收货地址 |
| address_id | int    | 地址ID   |

返回参数：

样例：

```json
{
    "status": "200",
    "code": "0",
    "msg": "修改成功",
    "data": []
}
```

#### 17.删除地址

url：/api/member/address/del?auth_key=V83Oh7Gnkp67tpsxobfY856b2VnWyXUg&vipNo=1586016163&address_id=1

请求方式：POST

请求参数：

| 参数名     | 类型   | 描述   |
| ---------- | ------ | ------ |
| auth_key   | String | 认证码 |
| vipNo      | String | 会员id |
| address_id | int    | 地址ID |

返回参数：

样例：

```json
{
    "status": "200",
    "code": "0",
    "msg": "删除成功",
    "data": []
}
```

#### 18.地址列表

url：/api/member/address/address_list?auth_key=V83Oh7Gnkp67tpsxobfY856b2VnWyXUg&vipNo=1586016163

请求方式：POST

请求参数：

| 参数名   | 类型   | 描述   |
| -------- | ------ | ------ |
| auth_key | String | 认证码 |
| vipNo    | String | 会员id |

返回参数：

样例：

```json
{
    "status": "200",
    "code": "0",
    "msg": "收货地址列表",
    "data": [
        {
            "ID": "2",
            "NAME": "邹昊",
            "TELEPHONE": "15102362456",
            "ADDRESS": "工农兵路22号",
            "VIPCARDNO": "1586016163",
            "DELFLG": "0",
            "CREATEDATE": "2020-04-05 15:11:11.000",
            "UPDATEDATE": "2020-04-05 15:11:11.000",
            "SHOPNO": "SHOP01"
        }
    ]
}
```

#### 19.地址详情

url：/api/member/address/address_info?auth_key=V83Oh7Gnkp67tpsxobfY856b2VnWyXUg&vipNo=1586016163&address_id=2

请求方式：POST

请求参数：

| 参数名     | 类型   | 描述   |
| ---------- | ------ | ------ |
| auth_key   | String | 认证码 |
| vipNo      | String | 会员id |
| address_id | int    | 地址id |

返回参数：

样例：

```json
{
    "status": "200",
    "code": "0",
    "msg": "地址信息",
    "data": {
        "ID": 2,
        "NAME": "邹昊",
        "TELEPHONE": "15102362456",
        "ADDRESS": "工农兵路22号",
        "VIPCARDNO": "1586016163",
        "DELFLG": 0,
        "CREATEDATE": "2020-04-05 15:11:11.000",
        "UPDATEDATE": "2020-04-05 15:11:11.000",
        "SHOPNO": "SHOP01"
    }
}
```

#### 20.店铺详情

url：/api/shop/shop-info?auth_key=2WHVDfyDUQ5XOQj9nn0d8byR4hvHSFJ2&vipNo=1586016163

请求方式：GET

请求参数：

| 参数名   | 类型   | 描述   |
| -------- | ------ | ------ |
| auth_key | String | 认证码 |
| vipNo    | String | 会员id |

返回参数：

样例：

```json
{
    "status": "200",
    "code": "0",
    "msg": "shopInfo",
    "data": {
        "SHOPIMAGE": "/data/upload/avatar/20200329111838_383.png",
        "SHOPNAME": "聚美餐厅",
        "SHOPPHONE": "4651625165",
        "SHOPADDRESS": "爱上热望其二",
        "DISPATCHSTARTTIME": "8",
        "DISPATCHENDTIME": "16",
        "DISPATCHSCOPE": "1000",
        "STARTAMOUNT": "15",
        "AUTOACCEPTSWITCH": 0,
        "CREATEDATE": "2020-04-19 12:58:54.000",
        "UPDATEDATE": "2020-04-19 12:58:54.000",
        "SHOPNO": "SHOP01",
        "APPKEY": 1278,
        "DELFLG": 0,
        "STATUS": 1
    }
}
```

