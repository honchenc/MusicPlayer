# 更新日志

## v1.0.2701020931 (2027-01-02)

- 修复: 试听时播放条上仍显示高潮区间标记的问题
- 新增: 在线试听支持循环播放，且不会打断原来的播放进度与状态
- 优化: 酷狗歌曲的高潮试听定位更准确
- 修复: 在线试听/长按试听偶发起播异常或连续触发时相互干扰的问题
- 优化: 内置更新自动选择与设备匹配的安装包，无匹配时使用通用包
- 修复: 「播完整首再停」在等待自然播完期间可能被提前触发或与退出冲突的问题

## v1.0.2612241959 (2026-12-24)

- 修复: 用 suspendCancellableCoroutine 让取消真正中断阻塞 OkHttp 调用
- 修复: 入口统一走管线并缩短取消响应
- 修复: 返工改名兜底/自动入口/扫描目录与并发取消问题
- 修复: 下载统一走安全标签管线并保留不可写格式原件
- 修复: changelog 识别裸中文动词开头的提交(修复/加固/新增/优化/改用)
- 修复: 分离服务忽略缓存写入失败
- 优化: 改用单调时钟累计听歌时长
- 修复: 分离缓存写入失败仍提交索引
- 修复: 加固 Demucs teardown 异常清理
- 修复: Demucs 输出读取时序
- 修复: 变速播放时长统计
- 修复: 统计挂起会话三键改单 editor 原子写
- 新增: 睡眠定时上限 2h→8h
- 修复: 听歌时长按墙钟语义计速, 防进程死亡丢段, 跨午夜拆段归桶
- 修复: 日志查看展示原始日志行(非 ParsedLogLine 调试串) + 收紧筛选区留白
- 新增: 日志查看对话框加客户端筛选(级别/tag分组/关键字/时间范围)
- 修复: 发布签名口令外置 + UpdateManager 去掉 /sdcard 硬编码
- 修复: 修 invalidate 代次/摘执行器顺序 + poisonSource 日志携带实际 timeoutMs
- 修复: keep search results across rotation
- 修复: 复核回改 —— 单飞死条目清理防外来取消误伤, 看门狗预算参数化, 装载竞态防呆
- 修复: 期望大小改为持久化协商值, 根治上游大小漂移误判
- 修复: 在线音乐搜索/长按试听偶发卡住
- 修复: 人声分离模型下载失败、状态不可见与无法删除模型
- 新增: 自由旋转布局适配, 更新下载前台服务, 通知图标与个人页调整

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
