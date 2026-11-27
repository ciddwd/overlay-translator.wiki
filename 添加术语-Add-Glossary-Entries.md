# 如何添加术语？
# How do I add glossary entries?

术语用于统一人名、地名、物品名等固定译名，支持单条添加和从 JSON 文件批量导入。

Glossary entries help keep names, places, items, and other terminology consistent. You can add entries individually or import them from a JSON file.

## 单条添加 / Add One Entry

1. 打开「翻译设置」→「翻译库」，选择「术语」标签。
2. 点击添加按钮，选择「单条添加」。
3. 填写「原文词语」和「固定译名」，设置源语言、目标语言及生效范围。
4. 保持「启用」开启，点击「保存」。

<!-- -->

1. Open Translation Settings → Translation library and select the Terms tab.
2. Tap the add button and select Add one term.
3. Enter the Source term and Preferred translation, then set the source language, target language, and scope.
4. Keep Enabled turned on and tap Save.

## 批量导入 / Batch Import

1. 按下方示例准备 `.json` 文件。
2. 在「翻译库」的「术语」标签中，点击添加按钮，选择「批量导入」。
3. 点击「选择 JSON 文件」，选择术语文件。
4. 设置本次导入的源语言、目标语言、生效范围、分类、大小写规则和启用状态。
5. 在「已有相同术语」中选择「跳过」或「覆盖」。
6. 检查「导入预览」，取消不需要或有冲突的条目，点击「导入 N 条」。

<!-- -->

1. Prepare a `.json` file using the example below.
2. In Translation library, open the Terms tab, tap the add button, and select Batch import.
3. Tap Choose JSON file and select your file.
4. Set the source language, target language, scope, category, case sensitivity, and enabled status for this import.
5. Under Matching existing terms, choose Skip or Replace.
6. Review the import preview, deselect unwanted or conflicting entries, and tap Import N.

## JSON 格式 / JSON Format

每个对象是一条术语：`source` 是原文词语，`target` 是固定译名，两者都不能为空。将以下内容保存为 `glossary.json`，不要包含代码框标记。

Each object is one entry: `source` is the original term and `target` is its preferred translation. Neither can be empty. Save the following as `glossary.json`, without the code fence markers.

```json
[
  {"source": "セイバー", "target": "阿尔托莉雅"},
  {"source": "エクスカリバー", "target": "誓约胜利之剑"}
]
```

## 使用 AI 整理术语 / Prepare Entries with AI

可以让 AI 将已有词表或资料整理成可导入的 JSON。核对译名后，保存为 `.json` 文件导入。

You can ask AI to turn an existing word list or reference material into importable JSON. Check the translations, then save the result as a `.json` file and import it.

提示词：

Prompt:

```text
请将以下资料中的术语整理为 JSON 数组，每项只包含 source（原文）和 target（[目标语言]译名）两个字符串字段。去除重复项，只输出 JSON，不要解释或代码框。

[粘贴词表或资料]
```

```text
Turn the terms in the following material into a JSON array. Each entry must contain only two string fields: source (original term) and target ([target language] translation). Remove duplicates. Output only JSON, without explanations or code fences.

[paste your word list or reference material]
```

## 使用术语 / Use Glossary Entries

添加或导入后，在「翻译设置」中开启「译名一致性」并保存。目前支持 OpenAI 兼容和端侧 LLM 翻译。应用专用术语优先于全局术语；模型不保证每次都严格采用指定译名。

After adding or importing entries, enable Consistent terminology in Translation Settings and save. This currently works with OpenAI-compatible and on-device LLM translation. App-specific entries take priority over global entries; the model may not use the preferred wording in every result.