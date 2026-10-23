# NGA 评论监控（Scrapy + Tkinter）

一个自己用的小工具：定时抓取 NGA 论坛指定版块的新帖与回复，做简单的情绪统计，并在桌面窗口里看趋势。

2025 年 7 月写的。当时是为了给网易雷火的朋友所在小组做社区舆情监控，他们组一直用到今天。

## 这个仓库里有什么 / 没有什么

**有**：Scrapy 项目（spider、middleware、pipeline、settings）、一个 Tkinter GUI（参数配置、启停、图表）、一个把 JSON 转 Excel 的小脚本。

**没有**：任何抓取到的帖子、回复、昵称、UID 或 Cookie。仓库里 `.gitignore` 明确忽略 `.scrapy/` 缓存、`output.json`、`data/`、`nga_sample.html`——这些文件带着**别人的发言内容**，不属于可以公开分发的东西。

## 合规说明

这是个人内部工具，不是数据采集服务。使用前请自己确认：

- 遵守 NGA 的用户协议与 robots 规则，只抓公开可见的版块内容；
- 保持低频（代码里默认 `DOWNLOAD_DELAY = 5`、并发 4），不要压测对方站点；
- 抓下来的数据只在自己机器上做统计，**不再分发、不转存到公开仓库**；
- 需要登录态时用你自己的账号 Cookie，不要借用他人凭据。

## 运行

```bash
pip install -r requirements.txt

# 方式一：GUI（推荐）
python nga_monitor_gui.py

# 方式二：命令行
set NGA_UID=<你的NGA UID>
set NGA_COOKIE=<登录后的 cookie 字符串>   # 可选，需要登录态时才要
scrapy crawl nga_monitor -o data/output.json
```

UID / Cookie 一律从环境变量或 GUI 里填，**代码里没有默认值**——不填会直接报错提示。

> UID 在 NGA「我的 → 论坛用户中心」的地址栏里：`...&uid=xxxxxxxx`。

## 输出

`data/output.json`（本地生成，已 gitignore），字段：

```
fid, post_id, title, url, author, reply_count, post_time, crawl_time, content, comments, sentiment
```

`json_to_excel.py` 可以把结果转成表格看。

## 许可

个人项目，未声明开源许可。代码可读可参考，抓取的数据请自己按上面合规说明处理。
