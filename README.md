# 频闪生成协议

英文名：

```text
Strobe Generation Protocol
```

简称：

```text
StrobeGen
```

频闪生成协议用于把图片、视频等生成任务写成统一的 JSONL 任务清单。

核心目标：

```text
一行 JSONL = 一个生成任务。
图片和视频使用同一套任务框架。
所有参考素材统一通过 refs + @ImageN / @VideoN / @AudioN 等槽位引用。
协议只描述“要生成什么”，不记录“是否生成成功”。
协议不限制具体模型能力；模型支持多少素材、哪些模式和哪些参数，由生成软件适配层处理。
```

当前版本：

```text
strobegen.v1
```

## 快速示例

```json
{"v":"strobegen.v1","task":"CH-001-林照-V01","make":"image.character","model":"gpt-image-2","set":{"ratio":"4:3","quality":"2k"},"refs":[],"prompt":"4:3 角色资产板，精致半写实风格化 3D……","source":"资产/提示词/角色/CH-001-林照-V01.md","out":"D:\\path\\CH-001-林照-V01.png"}
```

## 目录

```text
频闪生成协议/
├── README.md
├── spec/
│   └── v1/
│       ├── README.md
│       ├── 核心字段.md
│       ├── 图片协议.md
│       ├── 视频协议.md
│       ├── 参考素材.md
│       └── 校验规则.md
├── examples/
│   ├── image-first.jsonl
│   ├── image-variant.jsonl
│   ├── image-multi-ref.jsonl
│   └── video-sg.jsonl
├── schema/
│   └── strobegen.v1.schema.json
└── CHANGELOG.md
```

## 阅读顺序

只想知道协议怎么用：

```text
spec/v1/README.md
spec/v1/核心字段.md
```

写图片生成任务：

```text
spec/v1/图片协议.md
spec/v1/参考素材.md
examples/image-first.jsonl
examples/image-variant.jsonl
examples/image-multi-ref.jsonl
```

写视频生成任务：

```text
spec/v1/视频协议.md
spec/v1/参考素材.md
examples/video-sg.jsonl
```

改生成工具：

```text
spec/v1/校验规则.md
schema/strobegen.v1.schema.json
```

## 边界

频闪生成协议只记录生成任务，不记录生成结果。

不要在任务 JSONL 里写：

```text
已生成
已通过
已入库
审核分数
失败原因
人工选择
返工意见
```
