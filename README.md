# 游泳秩序表解析筛查（Muse Skill）

本仓库按分支存放多个 Muse 技能：`main` / `gv-keepalive` 分支是 Google Voice 保活，本分支 `swim-order-panel` 是游泳秩序表解析筛查。

## 它做什么
- 上传游泳比赛秩序表文件，解析入库（文件先保存、解析状态可见、失败可重试不用重传）
- 按场项、项目、姓名、单位、组别筛查分组编排
- 接力单独成「接力组」，一键筛出全部接力
- 按姓名多选：搜索勾选多人先暂存、点确定才生效，同页显示多人的秩序
- 已确认的筛选刷新、返回、展开下拉都不丢

## 安装
把本分支的 `SKILL.md` 放到 Muse 的自定义技能目录（`~/workspace/custom-skills/swim_order_panel/SKILL.md`），然后对 Muse 说：「安装秩序筛查」。

## 许可证
MIT
