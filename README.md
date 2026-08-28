# dsh web profile · 插件清单

这是 DeepSeek Harness（DSH）Web profile（`~/.dsh/profiles/web`）的插件清单与环境定义，用于在多台设备间同步插件。

## 内容

| 文件 | 作用 |
| --- | --- |
| `package.json` | 插件依赖清单（`dependencies`）+ 加载顺序（`dsh.profile.bundles`） |
| `pnpm-lock.yaml` | 锁定每个插件的版本 / GitHub commit |
| `pnpm-workspace.yaml` | pnpm 安装结构（`nodeLinker: hoisted`） |
| `cordis.yml` | profile root 定义 |
| `cordis.patch.yml` | 用户自定义 patch 层（如禁用某皮肤） |
| `.dsh-market/state.json` | 插件市场状态 |
| `.dsh-skin-market/state.json` | 皮肤启用/禁用状态 |

## 在另一台设备恢复

```sh
# 1. 装 dsh（若未装）
pnpm add -g @deepseek-ai/dsh

# 2. 克隆本仓库到 profile 目录
git clone https://github.com/2845972116/dsh-web-plugin.git ~/.dsh/profiles/web

# 3. 安装全部插件（按 lock 文件精确复现）
cd ~/.dsh/profiles/web
dsh plugin --profile web install

# 4. 启动
dsh web
```

## 增删插件的工作流

在任一设备上增删插件后，把改动提交回本仓库：

```sh
dsh plugin --profile web add <插件>   # 或 remove
git add -A && git commit -m "add <插件>" && git push
```

另一台设备 `git pull` 后重新 `dsh plugin --profile web install` 即可同步。
