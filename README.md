# uo-aigc-model-image-processor-outsideprompt

版本 **2026.11.28** · 发布日期 2026-11-28 · 入口 [SKILL.md](SKILL.md)

## 用途

UO 批处理的外部提示词分支。明确调用提示词库后，匹配条目必须采用并记录来源，没有匹配时才根据图自写。

## 在 Codex 中调用

将仓库中的 Skill 文件夹放入 Codex 的 skills 目录，确认入口为 `SKILL.md`。在新对话中复制下面的指令并替换占位内容。

```text
同时使用 $uo-aigc-model-image-processor-outsideprompt 和 $uo-image-prompt-reference，处理「SKU 根目录」及「修改需求.xlsx」。每一步按条目选提示词并记录来源。
```

## 输入与交付

输入与主版相同。启用外部模式时，在计划与生成用 `--prompt-source-mode external`，可执行步骤用 `custom_steps` 和 `prompt_source` 记录。未点名提示词库时走内部规则。

Python、openpyxl、Pillow、requests；配置 `TOAPIS_API_KEY`，按需配置 Eagle MCP。输出成图、逐步计划和提示词来源。

