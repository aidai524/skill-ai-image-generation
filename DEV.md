# AI Image Generation Skill - 开发说明

## 项目概述

这是一个通用的 AI 图片生成 Skill，可被 OpenCode、Claude Code 等 AI 工具使用。

**核心功能**：
- 文本生成图片 (Text-to-Image)
- 参考图生成图片 (Image-to-Image)
- 批量生成
- 高质量 Prompt 工程指南

**设计原则**：
- 无依赖：纯 HTTP 调用，不需要 Python 环境
- 通用性：任何设备、任何 AI 工具都能使用
- API Key 参数化：使用时传入，无需环境变量

---

## 目录结构

```
skill-ai-image-generation/
├── SKILL.md           # 主 Skill 文件（AI 读取这个）
├── README.md          # 安装和使用说明
├── DEV.md             # 开发说明（本文件）
└── examples/          # 示例（可选）
    └── prompts.md
```

---

## 开发环境设置

### 1. 克隆仓库

```bash
git clone https://github.com/YOUR_USERNAME/skill-ai-image-generation.git
cd skill-ai-image-generation
```

### 2. 安装到 OpenCode

```bash
mkdir -p ~/.config/opencode/skills/ai-image-generation
cp SKILL.md ~/.config/opencode/skills/ai-image-generation/
```

### 3. 测试 Skill

在 OpenCode 中：
```
/skill ai-image-generation
```

---

## API 配置

### Dream API

- **Base URL**: `https://dream-api.newpai.cn`
- **获取 Key**: https://dream-api.newpai.cn
- **Key 格式**: `eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...`

### 参数说明

| 参数 | 可选值 | 默认值 | 说明 |
|------|--------|--------|------|
| prompt | 英文描述 | 必填 | 图片描述 |
| mode | fast / final | final | 快速/高质量 |
| resolution | SD / HD / 2K / 4K | 2K | 分辨率 |
| aspectRatio | 1:1 / 16:9 / 9:16 / 4:3 / 3:4 | 1:1 | 宽高比 |
| inputImage | Base64 | 可选 | 参考图 |

### 限制

| 限制项 | 值 |
|--------|-----|
| 参考图最大边长 | 512px |
| 参考图最大文件 | 100KB |
| 轮询间隔 | 5 秒 |
| 最大轮询时间 | 300 秒 |

---

## 相关代码

### Python 实现（高级功能）

位于 `/Users/joe/Apps/manniu/src/`：

| 文件 | 说明 |
|------|------|
| `client.py` | API 客户端，异步请求和轮询 |
| `generator.py` | 批量生成器，并发控制 |
| `models.py` | 数据模型定义 |
| `image_utils.py` | 图片压缩和缓存 |
| `main.py` | CLI 入口 |
| `state.py` | 状态管理（断点续传） |
| `report.py` | 报告生成 |

### 使用 Python CLI

```bash
cd /Users/joe/Apps/manniu
pip install aiohttp pillow
python -m src.main config.json --verbose
```

---

## 开发任务

### 待完成

- [ ] 测试 API 图生图功能（当前模型不支持）
- [ ] 添加更多模型选项
- [ ] 创建 GitHub Actions 自动发布
- [ ] 添加单元测试

### 已知问题

1. **图生图不可用**: 当前 API 模型 `gemini-3-pro-image-preview` 不支持图片输入
2. **API 文档不完整**: 需要更多 API 参数文档

---

## 发布流程

### 1. 更新版本

编辑 `SKILL.md` 头部的版本信息

### 2. 提交代码

```bash
git add .
git commit -m "Update: 描述变更内容"
git push
```

### 3. 用户安装

```bash
# OpenCode 用户
mkdir -p ~/.config/opencode/skills/ai-image-generation
curl -o ~/.config/opencode/skills/ai-image-generation/SKILL.md \
  https://raw.githubusercontent.com/YOUR_USERNAME/skill-ai-image-generation/main/SKILL.md
```

---

## 测试

### 测试 API 连通性

```bash
curl -s -X POST "https://dream-api.newpai.cn/v1/jobs" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"prompt": "A white minimalist cabinet, product photography", "mode": "fast"}'
```

### 测试完整流程

```bash
# 创建任务
RESPONSE=$(curl -s -X POST "https://dream-api.newpai.cn/v1/jobs" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"prompt": "Test image", "mode": "fast", "resolution": "SD"}')

JOB_ID=$(echo "$RESPONSE" | jq -r '.jobId // .id')
echo "Job ID: $JOB_ID"

# 轮询状态
for i in $(seq 1 12); do
  STATUS=$(curl -s "https://dream-api.newpai.cn/v1/jobs/$JOB_ID" \
    -H "Authorization: Bearer YOUR_API_KEY" | jq -r '.status')
  echo "Status: $STATUS"
  if [[ "$STATUS" == "SUCCEEDED" ]]; then
    curl -s "https://dream-api.newpai.cn/v1/jobs/$JOB_ID" \
      -H "Authorization: Bearer YOUR_API_KEY" | jq -r '.resultUrls[0]'
    break
  fi
  sleep 5
done
```

---

## 联系方式

- GitHub Issues: https://github.com/YOUR_USERNAME/skill-ai-image-generation/issues
- API 支持: https://dream-api.newpai.cn

---

## 更新日志

### 2026-03-16
- 重写 SKILL.md，移除 Python 依赖
- 添加 MCP 工具定义
- 添加参考图限制说明
- 创建开发文档
