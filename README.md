# lceda-ai-auto-pcb
嘉立创 EDA AI 生态热身赛，自然语言调用 CLI 自动生成 PCB
# lceda-ai-auto-pcb
嘉立创EDA AI 生态热身赛 - AI Agent 赛道

## 项目简介
输入自然语言电路需求，对接 WorkBuddy，调用嘉立创 EDA 专业版 CLI，自动新建工程、放置元器件、生成原理图与 PCB，支持 DRC 校验。

## 前置环境
1. 嘉立创 EDA 专业版（版本 ≥ V4.1.70，保持登录，开启半离线模式）
2. 终端可正常执行 `lceda-pro doctor`，CLI 桥接正常
3. WorkBuddy 接入嘉立创 EDA 技能，连通正常

## 运行流程
1. 打开嘉立创 EDA 专业版客户端
2. 终端执行 `lceda-pro open` 获取 sessionId
3. 在 WorkBuddy 输入电路需求，自动生成 JS 脚本并调用 CLI
4. EDA 客户端自动生成原理图、PCB，执行 DRC 检查
5. 查看 2D / 3D 预览效果

## 测试案例
- 案例 1：5V 四路 LED 指示灯板
- 案例 2：5V 两路 LED 指示灯板
- 案例 3：5V 转 3.3V LDO 简易电源板

## 演示视频
B 站 / 抖音：【后续粘贴你的视频链接】
话题：#嘉立创EDA AI生态热身赛
