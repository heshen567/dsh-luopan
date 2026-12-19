# DSH 罗盘

给 DeepSeek Harness（DSH）的分层导航插件：新人 / 入门 / 资深三条路线，一步一张卡，陪你走完。

当前版本：**v0.3.0**（罗盘改版：克莱因蓝、分层互动、正式文案、新人路线、设置→模型填 Key 指引）

仓库：https://github.com/heshen567/dsh-mengxin-shanglu

## 一句话安装

对你的 DSH 说一句话，让它自己装：

> 帮我安装这个 DSH 插件：https://github.com/heshen567/dsh-mengxin-shanglu

或者用命令安装（把仓库地址换成你的 fork 也可以）：

```sh
dsh plugin --profile web add https://github.com/heshen567/dsh-mengxin-shanglu
```

装好后重启 DSH（或硬刷新页面），左侧菜单栏会多出一行「罗盘」，点开就是卡片面板。

> 说明：上面命令的最终形式以 DSH 当前版本的插件安装方式为准；一句话让 DSH 自己装是最省事的，装不上它会告诉你卡在哪。

## 它解决什么

现有 DSH 教程全是「看」的：50 分钟视频、六千字长文、15 章白皮书，写给所有人、讲原理多于给动作、写完就过期。
罗盘反着来：一步一张卡，每卡一句话、一个动作、一个按钮，做一步讲一句。

## 三层路线

- **罗盘**：装好 DSH → 选开始方式（先充十块马上跑通 / 先办自己的 API Key）→ 选第一个任务 → 装插件（内置清单，不跳转 GitHub）→ 跑通 → 结业卡。
- **入门进阶**：配置模板抄作业（抄插件和设置，不抄模型；一键配置，DSH 自己装好）、插件怎么挑、模型怎么选才省钱、报错自救。
- **资深玩家**：发布自己的配置包（权限先选大类再选小类、模型搜索加选含自定义如 Claude/GPT）、插件安全评分。

## API Key 教程矩阵

国内十三家官方平台全覆盖：DeepSeek、通义千问（阿里云百炼）、智谱 GLM、Kimi、豆包（火山方舟）、文心（百度千帆）、混元（腾讯云）、MiniMax、阶跃星辰、讯飞星火、商汤日日新、百川智能、零一万物（已停个人 API，标注别办）。

每家统一卡片：官方入口 → 注册 → 实名 → 小额充值 → 创建 Key → 填进 DSH 选模型 → 验证 → 保管。带推荐模型（便宜档 / 强力档 / 免费档）和常见坑。只给官方入口，不推第三方中转。

## 插件包结构

```
dsh-mengxin-shanglu/
├─ package.json        清单：包名、版本、DSH bundle 与 client 声明
├─ cordis.patch.yml    往 Loader 插入本插件
├─ index.js            Host 半身（空 apply，本插件只有界面）
├─ client.js           Client 半身：左侧菜单入口 + 面板（原型页面 iframe 渲染）
├─ locale/zh.json      中文文案
├─ locale/en.json      英文文案
└─ icon.svg            路标图标
```

兼容 DSH `>=0.2.0`。只依赖 react，不引用 Harness 内部组件包。

## 待办

- 在真实 DSH 里实装验证（左侧入口、面板滚动、明暗主题）
- 配置模板插件清单换真实数据
- 插件商店嵌套待授权（现为内置精选清单）
- 面板从 iframe 原型逐步改为原生组件

## 许可

MIT
