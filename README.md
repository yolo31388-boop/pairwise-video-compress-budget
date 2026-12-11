# pairwise-video-compress-budget

## 场景

手机里存了三分钟的旅行视频，想压到能发出去的大小，压完人物脸糊成一片

## 说明

这是一个业务项目，入口在 mobile/pipeline.py。请根据需求修复现有实现，并保持现有目录结构与接口约定。

## 接口

- prepare(items)：可选的批量预处理。
- process(batch, options=None)：处理一批业务记录，返回与 batch 等长的结果列表。
- reset()：清理跨批状态。
