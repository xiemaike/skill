# Imagegen CLI 使用说明

## 输出文件

仓库不跟踪生成图片或以文本后缀伪装的二进制文件。运行生成命令后，输出仅保存在本地的 `output/imagegen/` 目录中。

仓库中的图片生成工具位于：

```text
.system/imagegen/scripts/image_gen.py
```

它默认调用 `gpt-image-2`。真实生成需要可访问 OpenAI Images API 的网络环境，以及环境变量 `OPENAI_API_KEY`。

## 1. 创建环境并安装依赖

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-imagegen.txt
```

## 2. 先做 dry-run

此步骤不访问 API，也不需要密钥，用来检查提示词、参数和输出路径：

```bash
python .system/imagegen/scripts/image_gen.py generate \
  --prompt-file prompts/orange-cat-on-moon.txt \
  --use-case stylized-concept \
  --style "cinematic digital illustration" \
  --composition "square hero composition, cat centered, Earth in upper-right background" \
  --lighting "soft blue rim light and warm reflected visor light" \
  --constraints "no text, no logo, no watermark" \
  --size 1024x1024 \
  --quality medium \
  --out output/imagegen/orange-cat-on-moon.png \
  --dry-run
```

## 3. 生成图片

设置密钥后，去掉 `--dry-run` 即可真实出图：

```bash
export OPENAI_API_KEY="你的 API 密钥"

python .system/imagegen/scripts/image_gen.py generate \
  --prompt-file prompts/orange-cat-on-moon.txt \
  --use-case stylized-concept \
  --style "cinematic digital illustration" \
  --composition "square hero composition, cat centered, Earth in upper-right background" \
  --lighting "soft blue rim light and warm reflected visor light" \
  --constraints "no text, no logo, no watermark" \
  --size 1024x1024 \
  --quality medium \
  --out output/imagegen/orange-cat-on-moon.png
```

生成结果会写入本地的 `output/imagegen/orange-cat-on-moon.png`。工具默认拒绝覆盖已有文件；确需覆盖时添加 `--force`。

> 不要把 API 密钥写入仓库、提示词文件或命令脚本中。
