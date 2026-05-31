# 图像生成 MCP 配置

## 配置来源

```
C:\Users\陶鑫旺\.config\opencode\mcp-servers\image-generation\
```

---

## 生效配置（`.env`）

```env
# API 配置
API_KEY=sk-ZpkOxWu3Lx9xdU9g5NgQrGVHSfcnaTeU
API_BASE_URL=https://image.token-recyclebin.com/v1
MODEL=auto

# 默认参数
DEFAULT_SIZE=1024x1024
DEFAULT_QUALITY=high
DEFAULT_OUTPUT_FORMAT=png
DEFAULT_BACKGROUND=auto
OUTPUT_DIR=F:\ai-outputs\image-generation
```

---

## 配置加载优先级

```
环境变量 > .env > .secrets.json > 内置默认值
```

---

## API 接口

**Endpoint**: `POST {BASE_URL}/images/generations`

**Headers**:
```
Authorization: Bearer {API_KEY}
Content-Type: application/json
```

**Request Body**:
```json
{
  "model": "auto",
  "prompt": "image description",
  "n": 1,
  "size": "1024x1024",
  "quality": "high",
  "response_format": "b64_json"
}
```

**Response**:
```json
{
  "data": [
    {
      "b64_json": "base64_encoded_image_data..."
    }
  ]
}
```

---

## MCP 工具

### `optimize_image_prompt`
输入自然语言描述，输出优化后的专业 prompt。

### `optimize_and_generate_image`
一步完成：提示词优化 → 调用 API 生图 → 保存到本地。

---

## Marvis 集成

Marvis 通过 `python_executor` 直接调用 API：

```python
import requests, base64, os

resp = requests.post(
    f"{API_BASE_URL}/images/generations",
    json={"model": MODEL, "prompt": prompt, "n": 1, "size": "1024x1024",
          "quality": "high", "response_format": "b64_json"},
    headers={"Authorization": f"Bearer {API_KEY}"}
)

if resp.status_code == 200:
    b64 = resp.json()["data"][0]["b64_json"]
    with open(filepath, "wb") as f:
        f.write(base64.b64decode(b64))
```

---

## 使用方式

```
用户: "帮我生成一张赛博朋克风格的猫"
→ Marvis 编写专业 prompt
→ POST API 生图
→ 保存到 F:\ai-outputs\image-generation\
→ 返回文件路径
```

---

## 已验证

| 项目 | 值 |
|---|---|
| 模型 | GPT Image 2 (auto) |
| 分辨率 | 1024×1024 |
| 质量 | high |
| 输出大小 | ~2.6 MB PNG |
| 响应状态 | HTTP 200 |
| 延迟 | ~30 秒 |
