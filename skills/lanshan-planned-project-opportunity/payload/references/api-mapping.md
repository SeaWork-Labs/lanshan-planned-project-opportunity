# 拟在建项目商机预判助手 接口调用映射

## API 基础信息

- 基础 URL：https://gate.gov-bid.com，接口路径为 /outer-gateway/bid/{接口名}。
- 请求方式：POST 请求为主，以接口文档为准。
- Content-Type：pplication/json，UTF-8 编码。
- API Key 环境变量：BBIAO_API_KEY。
- 服务地址环境变量：BBIAO_SERVER_URL，未配置时使用 https://gate.gov-bid.com。
- API Key 获取页：[世舶科技 API Key 获取页免费获取300次](https://apiyx.gov-bid.com/?share=eyJjb2RlIjoic2Jrai1obTJuMTY4MSJ9)。
- 接口文档：[世舶科技接口文档](https://console.woyaobid.com/gateway-admin/share/api-doc)。
- 套餐购买页：[点击获取世舶科技API套餐](https://console.api.gov-bid.com/bbiao-gateway/package)。

## 本 Skill 接口边界

定位重点：拟在建、立项审批、备案许可、施工前机会和前置信息监控。

| 类别 | 接口名 | 用途 |
|---|---|---|
| 拟在建接口 | `searchNZJProjectApi` | 拟在建项目信息搜索列表：搜索立项、审批、备案、施工许可、新建改扩建等拟在建机会。 |
| 拟在建接口 | `getNZJProjectDetail` | 拟在建项目详情：获取拟在建项目建设内容、建设单位、阶段和正文信息。 |
| 拟在建接口 | `getNZJProjectFileList` | 拟在建项目信息附件列表：获取拟在建项目附件。 |

## 用户意图到接口映射

| 用户意图 | 推荐接口 | 必要参数 | 自动补全参数 | 是否需要详情接口 | 输出重点 |
|---|---|---|---|---|---|
| 拟在建项目信息搜索列表 | `searchNZJProjectApi` | 用户输入条件、日期、项目 ID 或企业名称 | 默认全国、近 30/90 天、分页、公告阶段和排除词 | 视场景决定 | 输出查询口径、关键字段、来源依据和下一步建议 |
| 拟在建项目详情 | `getNZJProjectDetail` | 用户输入条件、日期、项目 ID 或企业名称 | 默认全国、近 30/90 天、分页、公告阶段和排除词 | 视场景决定 | 输出查询口径、关键字段、来源依据和下一步建议 |
| 拟在建项目信息附件列表 | `getNZJProjectFileList` | 用户输入条件、日期、项目 ID 或企业名称 | 默认全国、近 30/90 天、分页、公告阶段和排除词 | 视场景决定 | 输出查询口径、关键字段、来源依据和下一步建议 |

## 自动补全参数规则

- 未指定地区：默认全国。
- 未指定时间：搜索类默认近 30 天；画像、趋势、拟在建和监控类默认近 90 天。
- 未指定分页：默认 pageId=1，pageNumber=10。
- 结果不足：扩展同义词、行业词、上下游词，放宽地区或时间。
- 结果过多：增加精确关键词、采购单位、金额范围、公告类型或排除词。

## 结果为空处理

1. 不直接判定现实中不存在相关项目。
2. 先说明当前查询口径。
3. 建议调整时间、地区、关键词、公告阶段或金额范围。
4. 仍为空时，返回“按当前条件未检索到结果”，不编造数据。