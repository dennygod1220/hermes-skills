# hermes-skills

External shared skill directory for Hermes Agent.

## 用途

這個目錄提供一個可經由 GitHub 備份、版本控管的外部 skill 目錄，
可讓多個 Hermes Profile 共用其中的 skill。

## 使用方式

### 1. 在 config.yaml 中設定

`~/.hermes/config.yaml` 已經設定完成：

```yaml
skills:
  external_dirs:
    - ~/hermes-skills
```

### 2. 新增 skill

在對應分類目錄下建立 `skill-name/SKILL.md`：

```bash
mkdir -p ~/hermes-skills/software-development/my-skill
# 編輯 SKILL.md...
```

### 3. 版本備份

所有變更都在 git 中管理，可直接推到 GitHub：

```bash
cd ~/hermes-skills
git remote add origin git@github.com:你的帳號/hermes-skills.git
git push -u origin main
```

### 4. 多 profile 共用

不同 profile 的 `~/.hermes/profiles/<name>/config.yaml` 
都設定相同 `external_dirs` 路徑即可共用。

## 目錄結構

```
~/hermes-skills/
├── apple/
├── autonomous-ai-agents/
├── creative/
├── data-science/
├── devops/
├── email/
├── gaming/
├── github/
├── mcp/
├── media/
├── mlops/
├── note-taking/
├── productivity/
├── research/
├── smart-home/
├── social-media/
├── software-development/
└── .gitignore
```
