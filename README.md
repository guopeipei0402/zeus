<div align="center">
  <img width="100%" alt="Zeus Panel Interface" src="https://raw.githubusercontent.com/guodapei0402/zeus/refs/heads/main/photos/deployer.png" style="border-radius: 12px; box-shadow: 0 8px 24px rgba(0,0,0,0.2);" />
  <img width="100%" alt="Zeus Panel Status" src="https://raw.githubusercontent.com/guodapei0402/zeus/refs/heads/main/photos/updater.png" style="border-radius: 12px; box-shadow: 0 8px 24px rgba(0,0,0,0.2);" />
  <img width="100%" alt="Zeus Panel Interface" src="https://raw.githubusercontent.com/guodapei0402/zeus/refs/heads/main/photos/dark.png" style="border-radius: 12px; box-shadow: 0 8px 24px rgba(0,0,0,0.2);" />
  <br><br>
  <img width="100%" alt="Zeus Panel Status" src="https://raw.githubusercontent.com/guodapei0402/zeus/refs/heads/main/photos/light.png" style="border-radius: 12px; box-shadow: 0 8px 24px rgba(0,0,0,0.2);" />
  
  <br><br>

  <h1>⚡️ Zeus Panel（宙斯面板）</h1>
  <strong>基于 Cloudflare Workers + D1 的高级 VLESS 配置管理系统</strong>

  <br><br>

  <p>
    <a href="https://t.me/pgkj666"><img src="https://img.shields.io/badge/Version-1.3.7-0052CC?style=for-the-badge&logo=semver&logoColor=white" alt="Version"></a>
    <a href="https://cloudflare.com"><img src="https://img.shields.io/badge/Platform-Cloudflare_Workers-F38020?style=for-the-badge&logo=cloudflare&logoColor=white" alt="Platform"></a>
    <a href="https://t.me/pgkj666"><img src="https://img.shields.io/badge/Developer-IR__NETLIFY-00792D?style=for-the-badge&logo=telegram&logoColor=white" alt="Developer"></a>
  </p>
</div>

---

> [!NOTE]
> Zeus Panel 是一个功能完整的平台，拥有专属用户界面，无需独立服务器。该面板 100% 运行在 Cloudflare 免费基础设施上，可让您通过高级设置创建、管理和向用户提供订阅服务。

## ✨ 面板功能

* 👥 **高级用户系统：** 为每个用户单独精确设置允许流量（GB）和有效期天数，订阅到期时自动断开连接。
* 🔌 **用户并发控制（最大连接数）：** 可为每个账户精确设置允许同时连接的设备数量，并即时断开超额连接。
* 🛡 **强大的过滤绕过：** 完全支持 `Fragment` 设置（Length 和 Interval）以及浏览器指纹模拟（如 iOS、Chrome 和 Randomized）。
* 📡 **智能 IP 选择器（Clean IP）：** 自动从 GitHub 获取更新的 Cloudflare 干净 IP 列表，适用于不同运营商（MCI、Irancell、Shatel 等...），并自动应用于用户。
* 📊 **Cloudflare API 实时监控：** 集成 `Cloudflare GraphQL` 实时显示今日和过去 30 天的请求消耗量，防止账户被封禁。
* 🔄 **应用内更新（OTA）：** 通过设置菜单中的“检查更新”按钮即可获取新版本，不会对用户数据库造成任何干扰。
* 🔗 **多格式订阅：** 提供智能订阅链接（纯文本 + 现代 JSON 格式），同时支持安全端口（TLS）和普通端口（Non-TLS）。

---

## 🚀 全自动安装指南（Zero-Touch）

> [!IMPORTANT]
> **轻松安装：** Zeus 专属部署系统可在数秒内完成数据库创建、Worker 构建、变量绑定和链接激活等所有步骤，**无需编写任何代码**。

1. **进入部署网站：** 首先访问自动部署站点：

<br>
<div align="center">
  <h2>🚀 <a href="https://t.me/pgkj666"><b>进入 ZEUS 中文面板</b></a> 🚀</h2>
  <a href="https://t.me/pgkj666"><img src="https://img.shields.io/badge/Deploy-ZEUS_Panel-00792D?style=for-the-badge&logo=cloudflare&logoColor=white" alt="Deploy ZEUS"></a>
  <br><br>
</div>
<br>


2. 点击 **"获取 Token"** 选项。登录 Cloudflare 后，滚动到页面底部，点击蓝色的 **Continue to summary** 按钮。创建 Token 并复制它。

3. 将获取的 Token 粘贴到面板构建网站中的相应字段，然后点击 **"创建面板"** 按钮。

4. 面板创建完成后，点击 **"进入面板"** 按钮。（管理密码将在首次登录时配置）。

> [!WARNING]
> 请勿将密码透露给他人，也不要忘记密码！

---

## 🛠 状态页面功能

您的用户拥有专属的状态页面。通过打开自己的状态链接，他们可以实时查看以下内容：
- **连接状态：**（活跃、手动禁用、时间过期、流量用完）。
- **图表和统计：** 查看已用流量百分比和剩余天数。
- **二维码生成：** 显示二维码以便直接连接，无需复制链接。

---

## 📢 联系方式

* 📣 **TG 频道：** [@pgkj666](https://t.me/pgkj666)
* 💬 **交流群：** [@pgkj0402](https://t.me/pgkj0402)

