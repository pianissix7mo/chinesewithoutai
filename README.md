# Chinese Without AI：中文视频口播 Skill

主文件：**[SKILL.md](./SKILL.md)**（V2.10，完整自包含规则）。

适用：财经、科技、商业、教育、健康、科学、历史等中文视频的口播创作与编辑，尤其是带 Slide 和 Fish Audio 情绪标签的脚本。

重点：
- 直接讲事实和判断，不编造误解后再纠正，不写机械反转。
- 观看动力按需选用：信息缺口、真实情绪冲突、自我关联、有价值的新知；不强行套模板，严禁故意写错骗互动。
- 中文自然口述；每个 Slide 最多一个疑问句；不强行加 HOOK。
- Fish Audio S3 Pro Free（`s3-pro-free`）使用开放式英文方括号指令。新稿每页至少一条，通常 1–3 条；按实际语气选词，例如读财报数字时用 `[analytical, confident, measured]`。
- 只对未冻结稿件进行文字编辑；冻结稿逐字保留，用于后续素材制作。
- 最终完整口播稿放在一个代码块中，便于复制使用。

使用方式：将 SKILL.md 作为技能指令提供给使用的 AI 工作流，或复制至目标项目的技能目录（如 .agents/skills/chinese-narration/SKILL.md）。仅保存到 GitHub 不代表已经自动安装到任何 ChatGPT 会话、Project 或 Work 环境。
