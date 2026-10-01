# 更新日志

## v1.0.2610011322 (2026-10-01)

- 新增: JS 源编辑器改用 Sora 语法高亮(darcula), 精炼 js_help 并放大帮助弹窗
- 新增: 歌单详情页, 歌单拖拽排序按 rowid 持久化, 支持多选删除与单曲下载
- 修复: androidDebugApk 用 BuildCtx.workspaceRoot 定位 debug.keystore (修复 daemon 沙箱 cwd 下签名失败)
- 新增: 听歌时长统计(今日/本周/本月/近7天/时段分布/常听排行), Vico 图表展示
- 新增: 搜索改为独立 SearchActivity, 新增搜索历史(记录/删除/清空)
- 优化: 单个日志文件大小上限 1MB 改为 256KB (超限轮转, 最多保留 5 个)
- 修复: 记录恢复 StringSet 时丢弃的非字符串元素日志
- 修复: 恢复 StringSet 类型 —— Gson 把 JSON 数组反序列化为 ArrayList 而非 Set,
- 修复: 代码审查发现的 5 个问题
- 修复 JS 编辑器行号导致上下滑动卡顿
- 修复: UpdateManager force flag, build.mill dynamic baseDir, JsEngine invalidate race, URI permission, JS escaping
- 修复: shortSourceName lookup clean source name from MusicRepository
