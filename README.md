# 小程序 AI 评测复核台

给正在接入微信小微的小程序开发、测试团队。提交前检查 JSON，发版前比较两次评测，导出一份本地复测清单。

**[打开免费版](https://po-et.github.io/xiaowei-check/)**　·　[下载单文件](https://raw.githubusercontent.com/po-et/xiaowei-check/main/index.html)（另存为 index.html 后离线打开）　·　[反馈一次复测](https://github.com/po-et/xiaowei-check/issues/new?template=trial.md)

## 第一次试用

1. 打开页面。默认展示的是虚构数据。要检查真实项目，请选「读取本地 JSON」，或清空输入后粘贴自己的 `cases`。仅支持 UTF-8，最多 2 MiB。
2. 选对自测或提交场景。假设 52 条都没有 `negative`，提交前还得核对至少 8 条负例。先核对语义，再补用例。单靠改标签解决不了业务覆盖。
3. 选「版本与分数」，填同一份报告的分数。无历史版本就把上次一栏留空。遇到分项下降，先核对评测环境、模型和用例是否相同。
4. 下载清单，在微信开发者工具里复测。若遇到判断不一致，欢迎提 Issue，只描述可公开的最小复现。也可在 ima 搜索 Build with AI，阅读《AI工程实战｜案例与验收模板》中的第 25–27 篇。

## 能验证什么

静态检查用例数、标签组合、部分实体字段、重复意图和版本间的分数变化。对未注册公开服务标签及首次评测综合分的文档差异，只列明依据和不确定性。未接入微信后台，无法验证业务语义、实际接口覆盖率、线上生效、提审结果或账号权限。

本页无分析脚本，不自动上传或保存输入。在线访问由 GitHub Pages 提供，浏览网页和主动打开外链会产生正常网络请求。用例清单不含原始请求和实体内容，分数清单包含手填分数。两类清单都请自行保管，不要贴到公开反馈中。

## 规则来源

2026-12-19 核对 · [评测文件说明](https://developers.weixin.qq.com/miniprogram/dev/ai/instructions-for-evaluation-files.html) · [示例 JSON](https://p6ngateway.weixin.qq.com/mmbizwxaskillsvr/static/testcase-example.json) · [评测报告](https://developers.weixin.qq.com/miniprogram/dev/ai/evaluation/report.html) · [上线须知](https://developers.weixin.qq.com/miniprogram/dev/ai/launch-and-exit/launch-guidelines.html) · [离场须知](https://developers.weixin.qq.com/miniprogram/dev/ai/launch-and-exit/exit-guidelines.html)

Captain · v0.1 · 独立制作，与腾讯、微信无官方合作或隶属关系。
