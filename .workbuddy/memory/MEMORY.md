# 项目长期记忆(project-manager)

## 架构/约定

- 纯标准库 Tkinter 桌面 App;逻辑层 `pc_core.py`(零 tkinter,可无头测试),
  UI 层 `project_console.py`。构建:`./build.sh`(build|deploy|debug|run|clean)。
- 配置在 `~/Library/Application Support/ProjectConsole/projects.json`,
  密钥在同目录 `secrets.json`(0600)。改配置前先确认 App 是否在运行(会回写覆盖)。

## 踩过的坑

- **node 版本架构坑(2026-10-26)**:nvm 里 v14.21.3 是 x86_64 包,arm64 Mac
  无 Rosetta 时 spawn 即死(`Bad CPU type in executable`)。`_installed_node_versions()`
  已加 `_node_runnable()` 探测过滤;体检也会报「架构不匹配跑不起来」。
  老项目(engines>=8.9)自动匹配现会落到 16.20.2 而不是 14。
- **vue-element-admin 系列项目**(zhfw-managerweb/zhfwry-pcweb)用 dart-sass,
  直接跑 arm64 node 16 即可,不需要 node 14;zhfwry-phone 用 node-sass 4.14,
  仍需 node 14 原生绑定(arm64 无 Rosetta 跑不了,要么迁 dart-sass 要么装 Rosetta)。
- build.sh deploy 会 pkill 旧实例再替换桌面 App;验证启动用
  `pgrep -f "Desktop/项目管理工具.app"`,别用 `pkill -f MacOS/ProjectManager`(误杀)。
