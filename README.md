# 豆沙包 AI · 多模型聚合桌面助手

一句话提问，**9 家 AI 同时回答**，再由你指定的那一家汇总成一段话还给你。

Windows 桌面软件，安装界面支持 **10 种语言**（简体中文 / 繁体中文 / 英语 / 日语 / 韩语 / 法语 / 德语 / 西班牙语 / 俄语 / 葡萄牙语），默认跟随你的 Windows 系统语言。

---

## 一、它到底支持哪些 AI（全部列在这里）

| # | AI | 提供方 / 接口 | 可选模型 | 去哪申请 Key |
|---|---|---|---|---|
| 1 | 豆包 | 火山方舟 | doubao-seed-1-6-250615、doubao-seed-1-6-flash-250615、doubao-pro-32k、doubao-lite-32k | console.volcengine.com/ark |
| 2 | DeepSeek | 深度求索 | deepseek-chat、deepseek-reasoner | platform.deepseek.com |
| 3 | GPT | OpenAI | gpt-4o-mini、gpt-4o、gpt-4.1-mini、gpt-4.1 | platform.openai.com |
| 4 | 通义千问 | 阿里百炼 | qwen-plus、qwen-max、qwen-turbo、qwen-long | bailian.console.aliyun.com |
| 5 | 文心一言 | 百度千帆 | ernie-4.5-turbo-128k、ernie-4.5-turbo-32k、ernie-4.0-8k | console.bce.baidu.com/qianfan |
| 6 | 智谱清言 GLM | 智谱 AI | glm-4-flash、glm-4-plus、glm-4-air | bigmodel.cn |
| 7 | Kimi | 月之暗面 | moonshot-v1-8k、moonshot-v1-32k、kimi-k2-0905-preview | platform.moonshot.cn |
| 8 | 硅基流动 SiliconFlow | 聚合平台 | deepseek-ai/DeepSeek-V3、Qwen/Qwen2.5-72B-Instruct、moonshotai/Kimi-K2-Instruct | cloud.siliconflow.cn |
| 9 | 自定义接口 | 任意 OpenAI 兼容接口 | 你自己填地址和模型名 | — |

> 用几家就填几家的 Key，没填的会自动跳过。Key 只存在你自己的电脑里，不会上传到任何服务器。

---

## 二、怎么用

1. 到 [Releases](https://github.com/wangjianxi19/doushabao-ai/releases) 下载最新安装包，双击安装（默认装到 `D:\豆沙包AI`）。
2. 打开软件，在设置里把手上有的 AI Key 填进去（每家都有直达申请页的链接）。
3. 点主界面的 **🤖 选 AI**：
   - 勾选这次要问哪几家；
   - 下拉选一个「汇总方」——由它把几家答案合并成一段；
   - 或者选「全部告诉你」——每家各说一份，你自己挑。
4. 提问，等结果。

---

## 三、桌面的豆沙包（1.3.0 起）

- 一个可爱的小女孩形象常驻桌面：60fps 呼吸起伏、自然眨眼、多种表情。
- **左键**点她 → 摸头互动；**按住拖动** → 放到屏幕任意位置；**右键** → 直接弹出设置（表情 / 大小 / 声音），不用打开主程序。
- 声音默认关闭，在设置里可开。
- 第一次启动时，说明书旁边她会挥手跟你说「你好」。
- 桌面快捷方式图标就是她。

---

## 四、下载

| 版本 | 内容 | 下载 |
|---|---|---|
| **1.3.0** | 新增桌面豆沙包形象（会呼吸、眨眼、互动） | [下载](https://github.com/wangjianxi19/doushabao-ai/releases/tag/v1.3.0) |
| **1.2.0** | 9 家 AI 聚合 + 选 AI 面板 + 10 种语言安装界面 | [下载](https://github.com/wangjianxi19/doushabao-ai/releases/tag/v1.2.0) |

> 提示：GitHub 会自动去掉附件名里的中文，页面上显示为 `AI-1.2.0.exe` / `AI-1.3.0.exe`，下载后改回 `豆沙包AI-1.x.0.exe` 即可，内容完全一样。

---

## 五、常见问题

**必须全部填 Key 吗？**
不用。有一家就能用，填得越多对比越全面。

**会不会偷偷上传我的问题？**
问题只会发给你勾选的那几家 AI 官方接口，软件本身没有中转服务器。

**支持哪些 Windows？**
Windows 10 / 11，64 位。

**安装目录能改吗？**
固定安装在 `D:\豆沙包AI`，方便统一升级和卸载。

---

## 六、更新记录

- **1.3.0**：新增桌面豆沙包 AI 虚拟形象（呼吸 / 眨眼 / 表情 / 摸头 / 拖动 / 右键设置 / 开机问候）。
- **1.2.0**：新增「选 AI」面板与汇总方选择；安装界面 10 种语言、默认跟随系统；去掉协议页与安装模式页；安装目录固定 `D:\豆沙包AI`。
- **1.0.0**：首个可用版本，多模型聚合对话。
