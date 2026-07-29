# GitHub Pages 托管操作流程

本文说明如何将本项目的单页 HTML 发布到 GitHub Pages，以及后续如何更新、验证和回滚。

## 当前发布信息

- **GitHub 仓库：** `flyindancedzeric/Hungary`
- **发布分支：** `main`
- **主页文件：** `index.html`
- **站点地址：** `https://flyindancedzeric.github.io/Hungary/`
- **发布方式：** GitHub Pages 从 `main` 分支的根目录发布。

## 一次性准备

### 1. 配置 Git 提交身份

在首次使用的电脑上执行：

```bash
git config --global user.name "你的 GitHub 用户名"
git config --global user.email "你的 GitHub 邮箱"
```

### 2. 配置 GitHub SSH 密钥

本机使用 SSH 密钥访问 GitHub。先检查是否已有 Ed25519 密钥：

```bash
ls -l ~/.ssh/id_ed25519 ~/.ssh/id_ed25519.pub
```

如果两个文件都存在，可跳到「添加公钥到 GitHub」。如果不存在，生成一对新的 Ed25519 密钥：

```bash
ssh-keygen -t ed25519 -C "你的 GitHub 邮箱" -f ~/.ssh/id_ed25519
```

命令提示输入 passphrase 时：

- 建议设置一个本机保护密码；日常使用时可通过 macOS 钥匙串记住它。
- 若不需要，可直接按两次回车留空。

生成完成后，将公钥复制到剪贴板：

```bash
pbcopy < ~/.ssh/id_ed25519.pub
```

然后在 GitHub 中打开：`Settings` → `SSH and GPG keys` → `New SSH key`，选择 `Authentication Key`，粘贴公钥并保存。

如果需要明确指定该密钥，可在 `~/.ssh/config` 中添加：

```sshconfig
Host github.com
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519
  IdentitiesOnly yes
```

验证连接：

```bash
ssh -T git@github.com
```

看到 `Hi flyindancedzeric!` 即表示认证成功。

### 3. 启用 GitHub Pages

在仓库页面打开：`Settings` → `Pages`，按以下内容保存：

- **Source：** `Deploy from a branch`
- **Branch：** `main`
- **Folder：** `/(root)`

保存后，GitHub 会自动发布 `main` 根目录下的 `index.html`。

## 首次发布网页

> 当前仓库已经完成首次发布。以下步骤用于重新创建或迁移发布环境。

```bash
# 克隆仓库
git clone git@github.com:flyindancedzeric/Hungary.git
cd Hungary

# GitHub Pages 的入口必须是 index.html
cp /你的 HTML 文件路径/PriceObserver_Public_No_Login.html index.html

# 提交并推送
git add index.html
git commit -m "Publish static page"
git push origin main
```

## 日常更新网页

每次修改 HTML 后，进入本地仓库目录并执行：

```bash
# 用最新 HTML 覆盖网站首页
cp /你的 HTML 文件路径/PriceObserver_Public_No_Login.html index.html

# 先检查本次变更
git diff -- index.html

# 提交并发布
git add index.html
git commit -m "Update price observer page"
git push origin main
```

推送完成后，GitHub Pages 会自动重新部署。打开以下地址即可查看新版本：

```text
https://flyindancedzeric.github.io/Hungary/
```

## 发布验证

使用浏览器访问站点，或在终端检查 HTTP 状态：

```bash
curl -I https://flyindancedzeric.github.io/Hungary/
```

预期返回 `HTTP 200`。如果浏览器仍显示旧页面，请强制刷新：

- macOS：`Command + Shift + R`
- Windows / Linux：`Ctrl + Shift + R`

## 回滚到上一版本

先查看提交记录：

```bash
git log --oneline
```

确认需要撤销的提交后执行：

```bash
git revert <提交 SHA>
git push origin main
```

`git revert` 会创建一个新的反向提交，不会重写远端历史，适合已发布网站的安全回滚。

## 常见问题

### `Permission denied (publickey)`

说明 GitHub 未接受当前电脑的 SSH 公钥。先确认密钥是否存在：

```bash
ls -l ~/.ssh/id_ed25519 ~/.ssh/id_ed25519.pub
```

如果不存在，按「配置 GitHub SSH 密钥」中的命令生成。然后重新复制公钥，并确认添加到了当前使用的 GitHub 账户：

```bash
pbcopy < ~/.ssh/id_ed25519.pub
```

如果密钥存在但仍然失败，执行以下命令查看 SSH 实际尝试的密钥：

```bash
ssh -vT git@github.com
```

### GitHub Pages 返回 404

检查以下内容：

1. 仓库 `Settings` → `Pages` 是否已选择 `main` 和 `/(root)`。
2. `main` 分支根目录是否存在小写文件名 `index.html`。
3. 推送后等待部署完成，再刷新页面。

### 网页能打开但数据加载失败

GitHub Pages 只能托管静态文件。页面中访问 `10.*` 内网地址、本机服务或未配置跨域访问的 API 时，公网用户无法访问这些资源。此类 API 需要单独部署到可公开访问的 HTTPS 服务，并正确配置 CORS。
