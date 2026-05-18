# Python Google地图爬虫怎么做？用 ScraperAPI 绕过反爬的完整方案

## 为什么 Google 地图爬虫越来越难跑

去年我接了个本地商家数据采集的活儿，要从 Google Maps 上拉 3000 家餐厅的名称、评分、电话和营业时间。脚本写了不到 50 行，Selenium 配上 headless Chrome，本地跑了十分钟就被封 IP。换了三个代理池，要么速度慢到没法用，要么 IP 质量差到 Google 直接弹验证码。

折腾了一整个周末，最后是靠 ScraperAPI 把这事跑通的。它帮我处理了代轮换、浏览器指纹、验证码绕过这些脏活，我只管发请求、收 JSON。

这篇文章我把整个流程拆开讲：从 Google Maps 的反爬机制，到 Python 代码怎么写，到 ScraperAPI 各套餐怎么选最划算。

> **ScraperAPI 一句话概括**：一个 API 代理服务，你把目标 URL 丢给它，它帮你搞定 IP 轮换、请求头伪装、JS 渲染和验证码处理，返回干净的 HTML 或 JSON。适合需要大规模采集公开网页数据的开发者和数据团队。
>
> 👉 [查看 ScraperAPI 完整功能和免费额度](https://www.scraperapi.com/?fp_ref=coupons)

## Google 地图的反爬机制到底拦了什么

Google Maps 不是普通静态页面。它的数据通过多层 AJAX 请求动态加载，DOM 结构经过混淆，class 名每隔一段时间就变。我踩过的坑：

- **IP 频率限制**：同一 IP 连续请求超过 20 次左右就触发人机验证
- **浏览器指纹检测**：headless Chrome 的默认 navigator 属性会被识别
- **请求签名**：部分 API 端点带有时间戳签名参数，过期即失效
- **地理围栏**：不同地区 IP 返回的结果集不同，数据中心 IP 经常拿到空结果

用裸 requests 库直接请求？拿到的是一堆需要 JS 执行才能解析的 protobuf 编码数据。用 Selenium？慢，而且 Google 对自动化浏览器的检测越来越精准。

这就是为什么我最后选了 ScraperAPI 这类专门处理反爬的中间层——把基础设施的问题交给它，我专注写解析逻辑。

## Python + ScraperAPI 抓取 Google 地图的代码实现

### 基础请求方式

ScraperAPI 的用法极简。你拿到 API Key 后，把目标 URL 作为参数传给它的端点：

```python
import requests

API_KEY = "你的ScraperAPI密钥"
target_url = "https://www.google.com/maps/search/restaurants+in+shanghai"

params = {
    "api_key": API_KEY,
    "url": target_url,
    "render": "true",  # 启用JS渲染，Google Maps必须开
    "country_code": "cn"  # 指定出口IP地区
}

response = requests.get("http://api.scraperapi.com", params=params)
html = response.text
```

`render=true` 是关键参数。没有它，你拿到的 HTML 里不会有任何商家数据。

### 解析商家列表

拿到渲染后的 HTML，用 BeautifulSoup 或 lxml 提取结构化数据：

```python
from bs4 import BeautifulSoup

soup = BeautifulSoup(html, "html.parser")
results = soup.select('div[role="feed"] > div')

for item in results:
    name = item.select_one('a[aria-label]')
    rating = item.select_one('span[role="img"]')
    if name:
        print(f"商家: {name.get('aria-label')}")
    if rating:
        print(f"评分: {rating.get('aria-label')}")
```

实际项目中我会加上重试逻辑和请求间隔。ScraperAPI 本身会处理代理失败的重试，但网络波动还是可能导致超时。

### 批量采集与并发控制

如果你要采集多个城市、多个品类，并发数就很重要了。ScraperAPI 不同套餐的并发上限不一样，我一般用 `concurrent.futures` 控制线程池大小：

```python
from concurrent.futures import ThreadPoolExecutor, as_completed

urls = [
    "https://www.google.com/maps/search/cafe+in+beijing",
    "https://www.google.com/maps/search/gym+in+guangzhou",
    # ... 更多目标
]

def fetch(url):
    params = {"api_key": API_KEY, "url": url, "render": "true"}
    resp = requests.get("http://api.scraperapi.com", params=params, timeout=60)
    return resp.text

with ThreadPoolExecutor(max_workers=20) as executor:
    futures = {executor.submit(fetch, u): u for u in urls}
    for future in as_completed(futures):
        html = future.result()
        # 解析逻辑
```

Business 套餐给 50 个并发线程，跑 3000 个 URL 大概 40 分钟能跑完。我实测过。

👉 [立即注册 ScraperAPI 拿 5000 次免费请求额度试跑](https://www.scraperapi.com/?fp_ref=coupons)

## 为什么不自己搭代理池

我试过。用过 Bright Data 的住宅代理，也自己买过一批 IPv6 段搭 Squid。问题是：

1. **维护成本高**：代理池需要持续监控存活率，死掉的 IP 要及时剔除
2. **验证码还是得自己处理**：代理只解决 IP 问题，浏览器指纹和验证码是另一层
3. **成本不可控**：住宅代理按流量计费，Google Maps 页面渲染后动辄 2-5MB，跑 1 万页就是几十 GB 流量

ScraperAPI 把这些打包成一个 API 调用。每次请求消耗 1 个 credit（开 JS 渲染消耗 10 个），失败不扣费。对我这种偶尔跑批量任务的独立开发者来说，按需付费比养一套基础设施划算太多。

它也不是万能的。我遇到过的局限：

- Google Maps 的某些深层数据（比如商家的完整评论列表）需要多次翻页交互，单次 API 调用拿不全
- 高峰时段偶尔响应会慢到 30 秒以上
- 免费额度 5000 次听着多，开了 JS 渲染实际只够 500 次

但对于拉商家基础信息（名称、地址、电话、评分、营业时间）这个场景，够用了。

## ScraperAPI 全套餐对比

| 套餐 | 月请求量 | 并发线程数 | 地理定位 | JS 渲染 | 月价格 | 适合谁 | 链接 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Free | 5,000 credits | 5 | ✅ | ✅ | $0 | 验证可行性、小规模测试 | [免费注册试用](https://www.scraperapi.com/?fp_ref=coupons) |
| Hobby | 100,000 credits | 10 | ✅ | ✅ | $49/月 | 个人项目、小型数据采集 | [开通 Hobby 套餐](https://www.scraperapi.com/?fp_ref=coupons) |
| Startup | 500,000 credits | 25 | ✅ | ✅ | $149/月 | 中型项目、定期采集任务 | [开通 Startup 套餐](https://www.scraperapi.com/?fp_ref=coupons) |
| Business | 3,000,000 credits | 50 | ✅ | ✅ | $299/月 | 大规模商业采集、数据团队 | [开通 Business 套餐](https://www.scraperapi.com/?fp_ref=coupons) |
| Professional | 10,000,000 credits | 100 | ✅ | ✅ | $999/月 | 企业级、高频持续采集 | [开通 Professional 套餐](https://www.scraperapi.com/?fp_ref=coupons) |
| Enterprise | 自定义 | 自定义 | ✅ | ✅ | 联系销售 | 超大规模定制需求 | [联系 ScraperAPI 销售团队](https://www.scraperapi.com/?fp_ref=coupons) |

年付有折扣，大概能省 20% 左右。如果你确定要长期用，年付 Startup 比月付 Hobby 性价比高不少。

**credit 消耗说明**：普通请求 1 credit，开 JS 渲染 10 credits，开高级住宅代理 25 credits。Google Maps 必须开 JS 渲染，所以实际可用请求数要除以 10 来算。Hobby 套餐的 100,000 credits 实际能跑约 10,000 次 Google Maps 页面。

## 实战中的几个技巧

### 减少 credit 消耗

Google Maps 搜索结果页一次加载约 20 个商家。与其翻页（每翻一页消耗 10 credits），不如把搜索词拆细：

```python
# 不要这样：一个大范围搜索然后翻页
"restaurants in shanghai"  # 结果可能有几千条

# 这样更省：按区域拆分
areas = ["restaurants+in+jing'an", "restaurants+in+pudong", "restaurants+in+xuhui"]
```

### 用 Google Maps 的结构化搜索 URL

Google Maps 支持坐标+半径的搜索格式：

```python
# 以某个坐标为中心，搜索附近的咖啡店
url = "https://www.google.com/maps/search/coffee/@31.2304,121.4737,14z"
```

`14z` 是缩放级别，数字越大范围越小、结果越精确。我一般用 15z 配合网格化坐标来覆盖一个城市。

### 处理返回数据的编码问题

Google Maps 返回的部分数据藏在 `window.APP_INITIALIZATION_STATE` 这个 JS 变量里，是一段嵌套的 JSON 数组。用正则提取后需要处理 Unicode 转义：

```python
import re
import json

match = re.search(r'window\.APP_INITIALIZATION_STATE\s*=\s*(.+?);\s*window\.APP_FLAGS', html, re.DOTALL)
if match:
    raw = match.group(1)
    # 这里的数据结构比较复杂，需要逐层解析
```

这部分解析逻辑比较脆弱，Google 会不定期改结构。但基础字段（名称、坐标、评分）的位置相对稳定。

👉 [注册 ScraperAPI 免费试 5000 credits，跑通你的 Google 地图采集流程](https://www.scraperapi.com/?fp_ref=coupons)

## 和其他方案的对比

我用过的替代方案：

**SerpAPI**：专门做搜索引擎结果解析，Google Maps 支持不错，直接返回结构化 JSON。但价格贵很多，基础套餐 $75/月只有 5000 次搜索。如果你只需要搜索结果页的商家列表，SerpAPI 省去了解析的麻烦；但如果你要进入商家详情页抓更多字段，还是得配合通用爬虫方案。

**自建 Selenium 集群 + 代理**：灵活度最高，但运维成本也最高。适合有专职运维的团队，不适合个人开发者或小团队。

**Apify 的 Google Maps Scraper**：现成的 Actor，拖拽配置就能跑。但定制性差，遇到特殊需求（比如只抓特定字段、或者需要和自己的数据库联动）就得改它的代码，学习成本不低。

ScraperAPI 的定位在中间：比自建省事，比全托管方案灵活，价格也在中间档。对我来说，能用 Python 完全控制请求逻辑和解析逻辑，同时不用操心代理和反爬，这个平衡点刚好。

## 常见问题

### ScraperAPI 能抓 Google Maps 商家详情页吗？

能。把商家详情页的 URL（格式类似 `https://www.google.com/maps/place/...`）作为目标 URL 传入，开启 JS 渲染即可。详情页包含地址、电话、营业时间、评分、评论摘要等字段。

### 免费额度够测试 Google Maps 爬虫吗？

勉强够。5000 credits 开 JS 渲染后实际是 500 次请求。如果你只是验证代码逻辑和解析规则，500 次足够了。正式跑数据建议至少 Hobby 套餐。

👉 [先用免费额度跑通流程再决定](https://www.scraperapi.com/?fp_ref=coupons)

### 请求失败会扣 credit 吗？

不会。ScraperAPI 只对成功返回 200 状态码的请求计费。超时、被目标网站拦截、服务端错误都不扣。这点我确认过，跑了一批 URL 里有几十个超时的，账户余额没变。

### 抓取 Google Maps 数据合法吗？

这个问题比较复杂。Google 的 ToS 禁止自动化抓取，但公开展示的商家信息本身不构成商业秘密。实际操作中，大量数据公司都在做这件事。我的建议是：只抓公开可见的信息，不要尝试绕过登录墙，不要高频轰炸同一页面，采集的数据用于合理的商业分析用途。

### ScraperAPI 和 Bright Data 比哪个好？

不同定位。Bright Data 是代理网络提供商，给你 IP 资源，剩下的（请求构造、指纹伪装、验证码处理）你自己搞。ScraperAPI 是全包服务，你只管传 URL。如果你有能力自己处理反爬逻辑只缺 IP，Bright Data 更灵活；如果你想省事，ScraperAPI 上手更快。

### 并发数不够用怎么办？

升级套餐是最直接的方式。或者你可以在代码层面做队列控制，用 `asyncio.Semaphore` 限制同时发出的请求数，配合重试机制把失败的请求重新排队。实测 Business 套餐的 50 并发对大多数项目够用了。

### 能指定返回特定地区的 Google Maps 结果吗？

能。ScraperAPI 支持 `country_code` 参数，指定出口 IP 的国家。Google Maps 会根据请求来源 IP 返回对应地区的结果。比如你要抓日本的餐厅数据，设 `country_code=jp` 就行。

### 有没有现成的 Google Maps 数据解析库推荐？

没有特别成熟的。Google Maps 的 DOM 结构不稳定，专门的解析库维护成本高，大多数都是半废弃状态。我的做法是自己写解析函数，核心字段用多个选择器做 fallback，定期检查是否失效。

## 我的选择

如果你跟我一样，是个需要偶尔跑 Google 地图数据采集的独立开发者或小团队，Startup 套餐是性价比最高的起点。500,000 credits 除以 10（JS 渲染消耗）= 50,000 次 Google Maps 页面请求，按每页 20 个商家算，一个月能拉 100 万条商家基础数据。$149 换这个量级的数据，比自己搭基础设施省心太多。

我自己现在用的是 Business 套餐，因为我同时还在跑其他几个站点的采集任务。但如果只做 Google Maps 这一个场景，Startup 绑年付就够了。

👉 [直接选 ScraperAPI Startup 套餐，年付省 20%，我跑了一年没换](https://www.scraperapi.com/?fp_ref=coupons)
