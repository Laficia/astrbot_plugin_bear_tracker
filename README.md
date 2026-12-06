# 莫古环的魔法水桶

AstrBot 的《最终幻想 XIV》狩猎播报与群消息插件。提供 S 怪播报、地图标点、可触发提醒、狩猎车文字和图片查询，以及群转发与手动群发。

## 安装

需要 AstrBot 4.29.1 或更新版本。在 AstrBot 插件管理中安装 **莫古环的魔法水桶**，或从 [发布页](https://github.com/Laficia/astrbot_plugin_bear_tracker/releases/latest) 下载 ZIP 后上传安装。地图功能需要 Pillow 的 WebP 支持。Linux 生成中文图片时应安装中文字体，例如 Noto Sans CJK。

## 开始使用

打开插件的「S怪控制台」，选择发送机器人，填写接收群，再添加要监听的大区和服务器。分别设置实际出现播报与可触发提醒的模板，保存后生效。自动转发规则、来源群和目标群初始留空，可按需设置。旧版用户的设定保存在 AstrBot 插件数据目录。

| 用途 | 命令 |
| --- | --- |
| 管理本群的 S 怪播报 | `/S播报 开启`、`/S播报 关闭`、`/S播报 状态` |
| 查计时和怪物资料 | `/熊计时 水晶塔 雷德罗巨蛇 S`、`/熊资料 雷德罗巨蛇` |
| 查车表 | `/车表`、`/车表 莫古力`、`/车表 全部` |
| 查车图和线路 | `/车图 大区`、`/车线 编号` |

群内启停播报需要 AstrBot 管理员权限。QQ 官方机器人的发送能力受平台主动消息规则约束。配置、模板变量、提醒时间和故障排查见 [使用指南](docs/USER_GUIDE.zh-CN.md)。

## 来源与致谢

- 原魔法水桶转发引擎由 KirisameVanilla / ForwardBotPlugin 提供。原作者声明、组件源码与来源记录见 [MERGE.md](MERGE.md) 和 [组件目录](components/)。
- 实时 S 数据来自 [Bear Tracker](https://tracker.beartoolkit.com/timer)，条件和 A 怪点位来自[狩猎工具箱](https://119.29.119.179/)，车表来自[国服狩猎信息站](https://ffxivhuntcn.com/ShiJianShunXu)。
- 游戏地图与游戏内容属于其原权利人。
