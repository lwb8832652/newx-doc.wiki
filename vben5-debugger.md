# IDE 调试

> 原文：https://doc.iocoder.cn/vben5/debugger/

除了使用 Chrome 调试 JS 代码外，我们也可以使用 IDEA / WebStorm 或 VS Code 进行代码的调试。

## 1. IDEA 调试

友情提示：WebStorm 也支持。

① 使用 IDEA debug 功能，将前端项目运行起来。具体步骤如下：

![IDEA debug 前端项目](images/eb2a8bde22df.png)

② 点击链接，Windows 需按住 Ctrl + Shift + 鼠标左键，MacOS 需要按住 Shift + Command + 鼠标左键。如下图所示：

![点击链接](images/058012bfa5cd.png)

③ 点击后，会跳出一个独立的 Chrome 窗口。如下图所示：

![独立的 Chrome 窗口](images/5c6c0a672d28.png)

④ 打个断点，例如说 `src/api/core/auth.ts` 的登录接口。如下图所示：

![打个断点](images/3ae44b36780a.png)

⑤ 使用管理后台进行登录，可以看到成功进入断点。如下图所示：

![进入断点](images/247d420d4615.png)

## 2. VS Code 调试

友情提示：Cursor、CatPaw、Windsurf、Kiro 等也支持。

① 使用 npm 命令将前端项目运行起来，例如说 `npm run dev:antd` 或 `npm run dev:ele`。耐心等待项目启动成功~

② 点击 VS Code 左侧的运行和调试，然后启动 Launch，之后会跳出一个独立的浏览器窗口。如下图所示：

![独立的浏览器窗口](images/e8917b51c401.png)

③ 打个断点，例如说 `src/api/core/auth.ts` 的登录接口。如下图所示：

![打个断点](images/49a27af4a4f0.png)

④ 使用管理后台进行登录，可以看到成功进入断点。如下图所示：

![进入断点](images/b1a8b0d09959.png)
