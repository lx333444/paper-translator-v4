# 写作02｜学术语言润色 —— 提交纪律（SUBMIT.md）

> 本工作区同时/陆续存在多个挑战，本目录只放**写作02**（challenge-id `product-arena-02-7051d92d`）的材料。
> 阅读15 在 `../reading15-kg/`、写作09 在 `../writing09-methods/`，互不混用。

## 目录结构

```
writing02-polish\
  submission\              ← 提交物：SKILL.md（顶层）+ README.md + resources\ + scripts\ + examples\
  challenge\               ← 题面：task.md / challenge.json / config.json
  trace\raw_messages.jsonl ← 本挑战的过程轨迹（提交时 --trace 指向它）
  notes\                   ← 提交说明等杂项
  bundle\                  ← 专属 bundle 输出
  github-upload\           ← GitHub 单文件版（网页端粘贴上传）
  打包上传\                 ← 需手动上传的打包文件
  selftest\                ← 本地自测（不进提交包）
```

## 每次提交的硬约束

1. **challenge-id** 永远为 `product-arena-02-7051d92d`。
2. **`--outputs` 与 `--skill` 都指向** `writing02-polish\submission\`（该目录顶层就是 SKILL.md，满足运行契约 `/app/submission/SKILL.md` 的预检）。
3. **`--no-auto-skills` 必带**：防止 CLI 从轨迹或扫描根目录自动拾取到其他挑战的 skill。
4. **`--trace` 永远显式指向** `writing02-polish\trace\raw_messages.jsonl`。
5. **`--bundle-out` 用专属文件名** `writing02-polish\bundle\writing02-arm.zip`。
6. 固定 `--model claude --harness harbor-lbg`。

## 标准提交命令

```powershell
$node = "C:\Program Files\nodejs\node.exe"
$cli  = "C:\Users\LX333\AppData\Roaming\npm\node_modules\@paper2arm\playground-cli\dist\index.js"
$env:PATH = "C:\Program Files\nodejs;$env:PATH"
$env:PLAYGROUND_TOKEN = "<token>"
$env:PLAYGROUND_API = "https://play.bohrium.com/api"

& $node $cli submit `
  --challenge-id product-arena-02-7051d92d `
  --outputs "D:\Boer\工作空间\挑战赛\writing02-polish\submission" `
  --skill    "D:\Boer\工作空间\挑战赛\writing02-polish\submission" `
  --trace    "D:\Boer\工作空间\挑战赛\writing02-polish\trace\raw_messages.jsonl" `
  --bundle-out "D:\Boer\工作空间\挑战赛\writing02-polish\bundle\writing02-arm.zip" `
  --no-auto-skills `
  --model claude --harness harbor-lbg
```

## 提交后查分

```powershell
& $node $cli status --attempt-id <ATTEMPT_ID>
& $node $cli attempt list
```

## 注意事项

- 提交前先 `--dry-run` 验证 bundle（看 outputs/ 与 results/ 是否有 .log/.pdf 等被拒文件）。
- `../ref-skills\`、`../reading15-kg\`、`../writing09-methods\` 属其他挑战，本目录工作时只读参考、不修改。
