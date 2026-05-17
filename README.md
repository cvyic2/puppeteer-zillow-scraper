# Puppeteer Zillow 抓取教程：ScraperAPI 实战配置 + 反封锁策略 + 房源数据批量采集方案详解

上个月一个做北美房产数据分析的朋友找我帮忙，他的 Puppeteer 脚本跑 Zillow 三天两头被封，IP 池烧钱不说，成功率还不到 40%。我花了两周时间把他的采集架构重新搭了一遍，核心改动就是把代理和反检测这块交给了 ScraperAPI。这篇文章把我踩过的坑和最终跑通的方案完整写出来，适合所有想用 Puppeteer 稳定抓取 Zillow 房源数据的人。

## 为什么 Zilow 是 Puppeteer 抓取的硬骨头

Zillow 的反爬机制在房产类网站里算顶级的。它同时部署了行为指纹检测、请求频率限制、JavaScript 渲染验证和 CAPTCHA 触发机制。单纯用 Puppeteer 裸跑，通常第 3-5 个请求就会触发人机验证，连续请求超过 20 次大概率直接 403。

我测试过几种常见方案的存活率：

- 纯 Puppeteer + 免费代理：成功率不到 15%，大部分代理本身就在 Zillow 黑名单里
- Puppeteer + 付费住宅代理池：成功率约 55-65%，但需要自己处理指纹、Cookie 轮换和重试逻辑
- Puppeteer + ScraperAPI：成功率稳定在 90% 以上，反检测和代理轮换全部由 API 端处理

差距这么大的原因很简单：ScraperAPI 在请求层面做了浏览器指纹模拟、自动 CAPTCHA 处理和智能代理轮换，这些如果自己实现至少要写 800-1000 行额外代码，而且维护成本极高。

👉 [查看 ScraperAPI 完整功能和套餐配置](https://www.scraperapi.com/?fp_ref=coupons)

## 我的 Puppeteer + ScraperAPI 实战架构

整套方案的核心思路是：让 Puppeteer 负责页面交互和数据提取，让 ScraperAPI 负责请求发送和反封锁。具体有两种接入方式。

### 方式一：代理端口模式

这是最简单的接入方法，把 ScraperAPI 当作 HTTP 代理使用，Puppeteer 的请求全部走这个代理通道：

```javascript
const puppeteer = require('puppeteer');

(async () => {
  const browser = await puppeteer.launch({
    args: [
      '--proxy-server=http://proxyserver.scraperapi.com:8001'
    ]
  });
  const page = await browser.newPage();
  await page.authenticate({
    username: 'scraperapi',
    password: 'YOUR_API_KEY'
  });

  await page.goto('https://www.zillow.com/homes/for_sale/', {
    waitUntil: 'networkidle2',
    timeout: 6000
  });

  // 提取房源列表数据
  const listings = await page.evaluate(() => {
    const cards = document.querySelectorAll('[data-test="property-card"]');
    return Array.from(cards).map(card => ({
      price: card.querySelector('[data-test="property-card-price"]')?.textContent,
      address: card.querySelector('address')?.textContent,
      beds: card.querySelector('[data-test="property-card-beds"]')?.textContent,
      sqft: card.querySelector('[data-test="property-card-sqft"]')?.textContent
    }));
  });

  console.log(listings);
  await browser.close();
})();
```

### 方式二：API 端点模式

如果你需要更精细地控制渲染参数（比如指定地理位置、启用 JavaScript 渲染），用 API 端点模式更灵活：

```javascript
const puppeteer = require('puppeteer');

const API_KEY = 'YOUR_API_KEY';

function buildScraperUrl(targetUrl) {
  const params = new URLSearchParams({
    api_key: API_KEY,
    url: targetUrl,
    render: 'true',
    country_code: 'us'
  });
  return `http://api.scraperapi.com?${params.toString()}`;
}

(async () => {
  const browser = await puppeteer.launch({ headless: true });
  const page = await browser.newPage();

  const targetUrl = 'https://www.zillow.com/san-francisco-ca/';
  await page.goto(buildScraperUrl(targetUrl), {
    waitUntil: 'networkidle2',
    timeout: 9000
  });

  // 等待房源卡片加载完成
  await page.waitForSelector('[data-test="property-card"]', { timeout: 3000 });

  const data = await page.evaluate(() => {
    // 提取逻辑同上
  });

  await browser.close();
})();
```

我个人更常用方式一，因为代码改动最小，原有的 Puppeteer 脚本只需要加两行配置就能跑起来。

👉 [立即获取 ScraperAPI 密钥开始测试](https://www.scraperapi.com/signup?fp_ref=coupons)

## 全套餐对比：选哪个取决于你的抓取量级

ScraperAPI 的套餐按 API 请求次数计费，每次成功请求消耗对应的额度。Zilow 这类需要 JavaScript 渲染的页面，每次请求消耗的额度会比普通静态页面多（渲染请求按 10个额度计算）。

| 套餐名 | 请求额度 | 并发数 | 地理定位 | 价格 | 适用场景 | 购买链接 |
| -------- | -------- | --------- | ------ | --------- | --- | --- |
| Hobby | 100,000 次/月 | 20 并发 | 支持 | **$49/月** | 个人项目、小规模房源监控 | [立即解锁 Hobby 套餐专属价](https://www.scraperapi.com/?fp_ref=coupons) |
| Startup | 1,000,000 次/月 | 50 并发 | 支持 | **$149/月** | 中等规模数据采集、多城市房源追踪 | [立即解锁 Startup 套餐专属价](https://www.scraperapi.com/?fp_ref=coupons) |
| Business | 3,000,000 次/月 | 100 并发 | 支持 | **$299/月** | 商业级房产数据平台、全美范围采集 | [立即解锁 Business 套餐专属价](https://www.scraperapi.com/?fp_ref=coupons) |
| Enterprise | 自定义 | 自定义 | 支持 | 按需报价 | 大型数据公司、需要专属 IP 池和SLA 保障 | [联系获取 Enterprise 定制方案](https://www.scraperapi.com/contact-sales?fp_ref=coupons) |

如果你只是想抓取单个城市的房源做分析，Hobby 套餐够用了。按 Zilow 渲染页面每次 10 额度算，100,000 额度大约能稳定抓取 10,000 个页面。我帮朋友搭的那套系统监控 5 个城市、每天更新一次，用的是 Startup 套餐，额度绑好还有富余。

## 我跑了两周总结的 Zilow 抓取避坑指南

这部分是我实际踩坑后总结的经验，不是从文档里抄的。

**请求间隔不能太规律。** 我一开始设了固定 3 秒间隔，跑到第 200 个请求就触发了验证。后来改成 2-7 秒的随机间隔，配合 ScraperAPI 的自动代理轮换，连续跑 2000 个请求没出问题。

**翻页逻辑要模拟真实用户。** Zilow 的列表页翻页不是简单改 URL 参数，它用的是动态加载。我的做法是用 Puppeteer 模拟滚动到底部，等待"下一页"按钮出现后点击，而不是直接构造翻页 URL。

**详情页和列表页要分开处理。** 列表页的反爬相对宽松，详情页严格得多。我的策略是先批量抓列表页拿到所有房源链接，存到队列里，然后用更大的间隔逐个请求详情页。详情页我会开启 ScraperAPI 的 `premium` 参数，虽然额度消耗翻倍，但成功率从 75% 提升到 95%。

```javascript
// 详情页请求示例 - 开启 premium 模式
const detailUrl = buildScraperUrl(zillowDetailLink);
// 在 params 中加入 premium: true
```

**数据提取要做容错。** Zillow 的 DOM 结构经常小改，我每周至少检查一次选择器是否还能命中。建议把选择器集中管理，改起来方便：

```javascript
const SELECTORS = {
  propertyCard: '[data-test="property-card"]',
  price: '[data-test="property-card-price"]',
  address: 'address',
  beds: '[data-test="property-card-beds"]',
  // Zillow 改版时只需要更新这里
};
```

ScraperAPI 提供 7 天免费试用，我建议先拿试用额度跑通整个流程再决定买哪个套餐。

👉 [立刻领取 7 天免费试用测试 Zillow 抓取](https://www.scraperapi.com/signup?fp_ref=coupons)

## 批量采集的完整工作流

跑通单个请求之后，真正的挑战是如何稳定地批量采集。我最终跑通的工作流长这样：

1. 用 ScraperAPI 的地理定位功能，按城市维度分批请求 Zillow 列表页
2. 每个城市的列表页翻页抓取所有房源卡片的基础信息（价格、地址、面积、链接）
3. 把详情页链接存入 Redis 队列
4. 用 worker 进程从队列取链接，通过 ScraperAPI premium 模式逐个抓取详情页
5. 详情页数据（完整描述、历史价格、学区信息、税务记录）存入 MongoDB
6. 失败的请求自动重入队列，最多重试 3 次

并发控制是关键。虽然 Startup 套餐支持 50 并发，但我实测对 Zilow 用 15-20 并发效果最好，再高反而触发率上升。

```javascript
const pLimit = require('p-limit');
const limit = pLimit(15); // 控制并发为 15

const tasks = urls.map(url => 
  limit(() => scrapeZillowDetail(url))
);

const results = await Promise.allSettled(tasks);
```

这套架构我跑了两周，日均采集 3000-4000 个房源详情页，成功率维持在 91-94% 之间。失败的基本都是 Zillow 自身的 5xx 错误，不是被封。

## 常见问题解答

### Puppeteer 抓取 Zillow 为什么总是被封？

Zillow 检测的不只是 IP，还包括浏览器指纹、TLS 指纹、请求头一致性和行为模式。单纯换 IP 解决不了问题，需要同时处理指纹和行为层面的伪装，ScraperAPI 在请求层面自动处理了这些。

### ScraperAPI 的 render 参数和直接用 Puppeteer 有什么区别？

开启 render 参数后，ScraperAPI 服务端会用自己的浏览器集群渲染页面，返回渲染后的 HTML。你本地的 Puppeteer 拿到的是已经渲染好的内容，不需要再等 JavaScript 执行。适合只需要提取数据不需要交互的场景。

### 抓取 Zillow 数据有法律风险吗？

公开展示的房源信息属于公开数据，但 Zillow 的服务条款禁止自动化抓取。实际操作中，控制频率、不对服务器造成负担、数据用于分析而非原样转售，风险较低。具体合规问题建议咨询律师。

### 免费套餐够测试用吗？

ScraperAPI 提供 5000 次免费 API 请求用于测试。按 Zillow 渲染页面每次 10 额度算，大约能测试 500 个页面，足够验证整个流程是否跑通。

### 为什么我的 Puppeteer 脚本通过 ScraperAPI 后变慢了？

渲染请求本身需要 ScraperAPI 服务端启动浏览器实例，加上代理路由，单个请求耗时通常在 8-15 秒。这是正常的。通过并发控制来提升总体吞吐量，而不是追求单个请求的速度。

## 我的最终选择

如果让我重新选一次，我还是会用 ScraperAPI 的 Startup 套餐配合 Puppeteer 来抓 Zillow。原因很实际：自己搭代理池 + 反检测方案的开发时间至少两周，维护成本每月 10-15 小时，而 Startup 套餐 **$149/月** 买的是省心。我那个朋友现在每天花 5 分钟看一眼监控面板，数据自动入库，比之前手动修脚本的日子舒服太多。

对于刚开始做 Zillow 数据采集的人，我的建议是先用免费额度跑通流程，确认数据能拿到、格式能解析，再根据实际采集量选套餐。别一上来就买大套餐，Hobby 对大多数个人项目已经够了。

👉 [直达 ScraperAPI 官网锁定当前定价](https://www.scraperapi.com/?fp_ref=coupons)
