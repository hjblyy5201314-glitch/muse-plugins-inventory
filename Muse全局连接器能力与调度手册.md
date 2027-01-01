# Muse 全局连接器能力与调度手册
体检日期：2027-01-01（更新版，含新连 GitHub/Notion；只读测试）

## 状态分级说明
已连接 ≠ 有工具 ≠ 过权限 ≠ 实测通过。下表按实测证据分级，无证据不声称可用。

## 实测通过（2027-01-01 只读复核）
- GitHub（github，2027-01-01 新连）：status connected，get_me 实测读到账号 hjblyy5201314-glitch；工具含 search_repositories/search_code/get_file_contents 等只读，写操作（建仓/PR/推送）每次需批准。用途：搜仓库看代码装插件。注：选仓库安装页曾 404 跳转，但连接器本身实测通；私有仓访问未验证。
- Notion（notion，2027-01-01 新连）：status connected，notion-get-self 实测读到工作空间「h lyy的工作空间」；工具含 notion-search/fetch/create-pages/create-database 等，写操作需确认。用途：选题库、复盘、数据存档。
- OpenRouter（custom.openrouter）：key 查询实测，免费层、额度未用；此前 chat 实测 gemma-4-31b-it:free 成功，每天50次，忙时429换模型。
- Pollinations（custom.pollinations）：models 实测通；此前 chat 实测成功；2027-01-01 生图实测成功（flux.1-schnell），无视频能力。
- Cloudflare（custom.cloudflare）：verify 实测 Token active；此前 Workers AI llama-3.1-8b 实测成功，每天1万 Neurons。DNS/安全规则/账户设置未授权不碰。
- Google Drive/Docs/Sheets：三者 status 均 connected（2027-01-01 复核）；此前存储检查实测。写操作需确认。
- Facebook（facebook_cli）：2027-01-01 `me` 只读实测通（此前凭证被拒连接不上，现已恢复）；发布/评论等写操作未经确认不做。
- Instagram（instagram）：2027-01-01 `accounts` 只读实测通（此前显示连接未实测）；发布等写操作未经确认不做。
- OpenTable（opentable）：2027-01-01 status connected；未做预订测试，不擅自预订/取消。
- Interests（meta_interests）：interests.md 存在=已连接；真实功能是兴趣/购物偏好摘要共享给 Meta 个性化，非工具型，不猜测调用。
- 小红书：无官方连接器，云浏览器扫码登录（账号「回首过往」），2027-01-01 已实际发图文并查数据。

## 暂时不可用
- Gemini（custom.gemini）：已整合剔除入可恢复回收站 ~/workspace/trash-20261231/，项目无免费层、生成403需绑卡，按不绑卡纪律不用；密钥仍在安全保管，日后绑卡可恢复。

## 调度规则
- 文案/选题/推理：OpenRouter 免费模型 → Pollinations → Cloudflare Workers AI 依次备用；Gemini 不可用不排。
- 生图：Muse 媒体优先（视频地区不可用 2027-01-01 实测）；Pollinations 生图已实测可作备用；视频哪个能生成走哪个（用户 2027-01-01 定）。
- 找/装插件：GitHub 搜仓库看代码 → link-vet 体检 → 审查安装。
- 存档：Notion 选题库/复盘，Drive 存文件，Docs 写报告，Sheets 做数据表/日历。
- 发布：小红书云浏览器（标签点蓝、开AI声明）；Facebook/Instagram 只读已通，发布须用户明确授权。
- 餐厅：OpenTable 已连接，预订/取消须确认。
- 失败处理：识别错误（权限/参数/网络/服务/工具不存在）→ 换已授权备用 → 报告原因，不虚构结果。
- 安全：不泄露密钥/令牌；不改 Cloudflare DNS/安全规则；不删文件；不付款；外部写入/发布/删除/账号设置先说明并取得明确授权；测试优先只读。

## 全局资源盘点 2027-01-01 22:35
- 47自装技能+5自定义连接器+14本地工具；GitHub/Notion/OpenRouter/Cloudflare只读实测通。
- 调度：唯一负责人、去重、防重复发布、失败跳过换备用、写操作授权。
- 不可用：Gemini(绑卡剔除)、Muse媒体视频(地区)、Pollinations无视频、Colab Wan2.2-5B OOM(GGUF可跑预览)。
- 重复分工：视频提示词库/设计四件/运营五件为总纲+专项，不删。
- 定时开：技能盘点09:59、周一评估/Google存储、1/2小红书复查；关：日报06:00、凌晨学习02:00。
