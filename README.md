# MediaServiceCore

非官方 YouTube Java API。

## 与 NewTube 的关系

本仓库是 [`wochatchat/newtube`](https://github.com/wochatchat/newtube) 必需的 Git 子模块。NewTube 使用这里的 `youtubeapi` 和 `mediaserviceinterfaces` 模块进行构建；NewTube 的 `.gitmodules` 指向本仓库，并固定到一个特定提交。

NewTube 锁定的版本包含一项应用语言修复：`youtubeapi/src/main/java/com/liskovsoft/youtubeapi/innertube/core/Session.kt` 会在创建 InnerTube 会话时使用应用语言。如果未先迁移这项修改并更新 NewTube 的子模块配置，就将依赖切回上游或删除本仓库，可能导致全新 CI 构建失败，也可能让播放页服务端文案显示为错误语言。

**只要 NewTube 仍将本仓库作为子模块引用，就不要删除本仓库。** 如需移除，先将必要修改迁移到 NewTube 可访问的依赖中，更新 NewTube 的 `.gitmodules` 和子模块固定提交，再通过全新递归克隆验证构建成功。
