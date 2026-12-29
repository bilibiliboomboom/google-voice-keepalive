# Muse 技能库

一个仓库、按分支存放多个 Muse 技能：

- `main` / `gv-keepalive`：Google Voice 保活（智能保活、防重复、失败熔断）
- `swim-order-panel`：游泳秩序表解析筛查（接力组、人名多选暂存确认、刷新不丢）

## Google Voice 保活
防止免费 Google Voice 号码因长期不用被回收：建保活面板，默认智能保活（满 30 天无主动发出才触发、轮换 1 位好友发名句金句），防重复、失败熔断只通知一次、到期前预检登录。

安装：把 `gv-keepalive` 分支的 `SKILL.md` 放到 `~/workspace/custom-skills/google_voice_keepalive/SKILL.md`，对 Muse 说「安装 GV 保活」。

## 游泳秩序表解析筛查
上传秩序表解析入库，按场项/项目/姓名/单位/组别筛查；接力单独成组，人名多选暂存确认，已确认筛选刷新不丢。

安装：切到 `swim-order-panel` 分支，把 `SKILL.md` 放到 `~/workspace/custom-skills/swim_order_panel/SKILL.md`，对 Muse 说「安装秩序筛查」。

## 许可证
MIT
