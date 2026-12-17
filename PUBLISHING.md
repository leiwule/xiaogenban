# GitHub 发布设置

## 仓库信息

- 仓库名：`xiaogenban`
- 可见性：Public
- 描述：`小跟班班主任学生通讯录：学生档案、家长联系、住宿管理、Excel 导入、沟通记录，数据只存本机。`
- Topics：`android`、`pwa`、`teacher`、`student-management`、`excel`、`offline`、`privacy`
- 默认分支：`main`

## 上传后要做

### 1. 开启 GitHub Pages

仓库 → Settings → Pages：

- Source：`Deploy from a branch`
- Branch：`main`
- Folder：`/docs`
- 保存

站点地址通常是：

```
https://leiwule.github.io/xiaogenban/
```

如果启用后 404，等几分钟，确认 `docs/index.html` 存在、`docs/.nojekyll` 已提交。

### 2. 创建 Release

仓库 → Releases → Draft a new release：

- Tag：`v1.1.0`
- Title：`小跟班 v1.1.0`
- 附件：`release/xiaogenban-v1.1.0.apk`
- 说明：复制 `CHANGELOG.md` 的 v1.1.0 内容

下载地址会变成：

```
https://github.com/<GitHub用户名>/xiaogenban/releases/download/v1.1.0/xiaogenban-v1.1.0.apk
```

### 3. 更新 README 里的站点地址

README 已使用实际用户名 `leiwule`：

```
https://leiwule.github.io/xiaogenban/app/
```

### 4. 隐私政策 URL

GitHub Pages 开启后，可填：

```
https://leiwule.github.io/xiaogenban/privacy.html
```

用户协议：

```
https://leiwule.github.io/xiaogenban/user-agreement.html
```

### 5. 建议

- 首次发布后先在手机打开 `/app/`，确认网页版能启动。
- APK 下载按钮指向 `docs/download/xiaogenban-v1.1.0.apk`。
- 更新版本时保留旧 APK 文件名，避免 README 和 Release 链接失效。
- 不要在公开仓库上传真实学生数据、手机号、住址或备份 JSON。

## 当前状态（已发布）

- 仓库：https://github.com/leiwule/xiaogenban
- GitHub Pages：https://leiwule.github.io/xiaogenban/
- 网页版：https://leiwule.github.io/xiaogenban/app/
- 隐私政策：https://leiwule.github.io/xiaogenban/privacy.html
- 用户协议：https://leiwule.github.io/xiaogenban/user-agreement.html
- 版权声明：https://leiwule.github.io/xiaogenban/copyright.html
- Release：https://github.com/leiwule/xiaogenban/releases/tag/v1.1.0
- APK：https://github.com/leiwule/xiaogenban/releases/download/v1.1.0/xiaogenban-v1.1.0.apk
- Pages 来源：main / docs
- 仓库只发布安装包、网页版和文档，不公开源代码。
- v1.0.0 旧 Release、旧 APK 和旧 main 文件已删除；当前 main 只保留 v1.1.0。
- 仓库名沿用原地址；整个仓库的删除/重建需要 GitHub delete_repo 权限。
