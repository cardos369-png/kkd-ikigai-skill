# KKD Ikigai Skill｜商业蓝图

给想探索副业、自由职业或创业方向的人：把「我喜欢、我擅长」和「客户遇到什么、愿不愿付钱」分开验证。最后拿到一页商业蓝图、一个首试报价和一个能在 7 天内执行的小测试，而不是一份性格测评。

四圈是商业探索工具，不等同于日本的 Ikigai 概念，也不要求把兴趣变现。[阅读方法来源](references/sources.md)

## 在 Codex 使用

在要用它的项目根目录运行：

```sh
mkdir -p .agents/skills
git clone https://github.com/cardos369-png/kkd-ikigai-skill.git .agents/skills/kkd-ikigai-skill
```

然后在 Codex 调用 `$kkd-ikigai-skill`。例如：

> 我喜欢拍产品，帮过两家咖啡店拍图，但还没收费。每周只有 5 小时。帮我比较两个方向，给我一页商业蓝图和 7 天试验。把事实和猜测分开。

Skill 本身不需要第三方账户或 API 密钥。默认只规划，不代发消息、收款、买工具或发布内容。不承诺收益，也不把点赞或口头意向当成交。

- [一页蓝图与完整示例](references/blueprint.md)
- [手动验收场景](tests/scenarios.md)
