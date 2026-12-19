# open-source-publish

将 Claude Code Skill / 脚本 / 小型项目一键发布到 GitHub 的标准化流程工具。自动判断类型并适配清洗规则与 README 模板。

**安装入口**　从默认分支获取 [SKILL.md](SKILL.md)。Releases 中以 `sub2api-patched` 开头的附件属于另一条构建流程，安装本 Skill 无需下载。发布前请人工确认文件清单、敏感信息、许可选择和目标仓库可见性。

[浏览器自动化 Skill](https://github.com/Yi-Lings/browser-auto-skill) · [全部工具](https://github.com/Yi-Lings/Yi-Lings)

## 功能

- **类型自判**：根据路径和文件特征自动判断 Skill / 脚本 / 小型项目
- **清洗**：按类型规则复制到隔离目录，自动排除 `.claude/`、`.env`、Token 等敏感内容
- **隔离**：在独立的临时目录操作，不污染原项目
- **文档**：按类型生成对应模板的 README.md 和 MIT LICENSE
- **提交**：`git init` → `add` → `commit` 一键完成
- **发布**：通过 `gh repo create` 创建公开仓库并 push
- **清理**：发布完成后自动删除临时目录
- **检查**：自动在浏览器打开 GitHub 仓库页供确认

## 环境要求

- [Claude Code](https://claude.ai/code) (AI 智能体环境)
- [Git](https://git-scm.com/) (≥ 2.0)
- [GitHub CLI](https://cli.github.com/) (`gh`，已登录账号)

## 安装说明

### 方式一：AI 智能体直接安装（推荐）

在 Claude Code 中输入：
```bash
请帮我装 https://github.com/Yi-Lings/open-source-publish 这个 skill
```
### 方式二：手动安装

```bash
git clone https://github.com/Yi-Lings/open-source-publish.git
cp -r open-source-publish ~/.claude/skills/open-source-publish/
```

## 使用说明

### 发布 Skill

在 Claude Code 中输入 `帮我开源 <skill-name> 这个 skill`：
1. 自动识别为 **Skill** 类型
2. 复制 SKILL.md + 必要附属脚本（如 `.py`/`.js`/`.sh`）到隔离目录
3. 生成 README.md + LICENSE
4. `git init` → `add` → `commit`
5. `gh repo create --public --push`
6. 清理临时目录
7. 自动在浏览器打开 GitHub 页面供检查

### 发布脚本（.py / .js / .sh 等）

在 Claude Code 中输入 `帮我发布这个脚本` 或 `发布 <path/to/script.py>`：
1. 自动识别为 **脚本** 类型
2. 复制主脚本 + README.md + LICENSE
3. README 适配命令行参数说明和使用示例

### 发布小型项目

在 Claude Code 中输入 `帮我开源这个项目` 或 `发布 <path/to/project/>`：
1. 自动识别为 **项目** 类型
2. 保留完整源码目录结构
3. 自动排除构建产物和敏感文件

### 迭代同步（更新后重新同步）

```bash
# 在待同步项目的本地仓库中，先核对目标与变更
git remote -v
git status --short
git diff
# 仅暂存本次确认的文件，按实际项目调整
git add -- README.md SKILL.md
git diff --cached
# 确认暂存内容和当前分支后再执行
git commit -m "docs: refresh skill instructions"
git push
gh repo view --web
```

## License

MIT
