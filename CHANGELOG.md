# 更新记录

## strobegen.v1

- 建立统一任务骨架：`v / task / make / model / set / refs / prompt / source / out`。
- 图片和视频共用多模态 `refs + slot` 参考素材机制，支持表达图片、视频、音频等素材。
- 图片协议覆盖首图、变体图、多参考图。
- 视频协议覆盖 `video.sg`、`video.clip`、`video.test`。
- 新增 JSON Schema 草案。
- 明确协议不限制具体模型能力；素材数量、上传字段和能力支持由生成软件适配层处理。
