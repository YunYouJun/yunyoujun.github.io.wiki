> 又拍云被多次攻击后，云存储已不在可靠，我决定转移到 Cloudflare 上来。

Cloudflare 的云存储名为 [R2](https://blog.cloudflare.com/zh-cn/r2-ga-zh-cn/)。

它提供了非常慷慨的免费用量：

- 10 GB/月的存储数据
- A 类操作 100 万次/月
- B 类操作 1000 万次/月

在上传之前，需要安装 [Wrangler CLI](https://dash.cloudflare.com/ecac80638e001ece1b79584ffef5e65a/r2/cli?from=overview)。

## R2 with worker 

- [Use R2 from workers](https://developers.cloudflare.com/r2/data-access/workers-api/workers-api-usage/)