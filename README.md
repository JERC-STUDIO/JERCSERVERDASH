🎮 JERC 生存服务器面板
 
一个单文件、零后端、纯前端的 Minecraft 服务器管理面板
GitHub Stars
GitHub Forks
GitHub Issues
License
Version 
 
✨ 
核心特性
 
特性 描述 
📦 单文件部署 整个面板只有一个  index.html  文件，上传即用 
🚫 零后端依赖 不需要任何服务器后端，纯前端运行 
🔄 GitHub 同步 所有数据通过 GitHub JSON 文件同步，修改即更新 
🎨 7种精美主题 深空蓝/暗夜紫/极光绿/烈焰红/日落橙/海洋蓝/经典黑 
🖼️ 自定义背景 支持图片URL、本地上传、视频背景 
🔧 全局设置 透明度调节、动画开关、自动刷新等 
📱 响应式设计 完美适配电脑、平板、手机 
⚡ 极速加载 单页应用，无刷新切换，秒开体验 
 
 
 
🚀 30秒快速部署
 
方法一：直接使用（推荐）
 
1. 下载 本仓库的  index.html  文件
2. 上传 到你的 GitHub 仓库
3. 开启 GitHub Pages：仓库设置 → Pages → 选择  main  分支 → 保存
4. 完成！几分钟后即可通过  https://jerc-studio.github.io/JERCSERVERDASH/  访问
 
方法二：Fork 部署
 
1. 点击右上角 Fork 按钮
2. 进入你 Fork 的仓库
3. 开启 GitHub Pages 即可
 
 
 
📝 基础配置
 
只需要修改  index.html  顶部的配置区域：
 
javascript  
// ==================== 配置区域 ====================
const GITHUB_BASE_URL = 'https://raw.githubusercontent.com/JERC-STUDIO/JERCSERVERDASH/main';
// ==================================================
 
 
然后在仓库根目录创建以下 JSON 数据文件：
 
-  bans.json  - 封号列表数据
-  leaderboard.json  - 排行榜数据
-  changelog.json  - 更新日志数据
-  announcements.json  - 公告数据
-  tutorials.json  - 插件教程数据
-  feedback.json  - 问题反馈数据
 
💡 数据模板可以在 Wiki 中找到
 
 
 
🎨 自定义主题
 
7种预设主题
 
点击设置页面的配色预览即可一键切换，所有主题都经过精心设计，保证文字清晰可读。
 
- 🔵 深空蓝（默认）
- 🟣 暗夜紫
- 🟢 极光绿
- 🔴 烈焰红
- 🟠 日落橙
- 🔵 海洋蓝
- ⚫ 经典黑
 
自定义背景
 
- 图片URL：输入任意网络图片地址
- 本地上传：选择本地图片作为背景
- 视频URL：支持 MP4 等格式的视频背景
- 透明度调节：实时调整卡片和导航栏的透明度
- 模糊度调节：调整背景毛玻璃效果强度
 
 
 
📱 功能页面
 
✅ 首页 - 服务器信息、最新公告、特色介绍
✅ 封号列表 - 查看所有封禁和禁言记录
✅ 排行榜 - 玩家积分、击杀数、存活时间排名
✅ 更新日志 - 服务器版本更新记录
✅ 公告动态 - 最新服务器公告和活动
✅ 关于我们 - 服务器介绍和联系方式
✅ 插件教程 - 服务器插件使用指南
✅ 问题反馈 - GitHub Issues 反馈入口
✅ 设置 - 外观和功能自定义
 
 
 
🖼️ 截图展示
 
电脑端 手机端 
电脑端截图 手机端截图 
 
深色主题 浅色主题 
深色主题 浅色主题 
 
📌 欢迎提交你的截图到 PR 中！
 
 
 
🤝 贡献指南
 
我们欢迎任何形式的贡献！
 
1. Fork 本仓库
2. 创建你的功能分支 ( git checkout -b feature/AmazingFeature )
3. 提交你的修改 ( git commit -m 'Add some AmazingFeature' )
4. 推送到分支 ( git push origin feature/AmazingFeature )
5. 打开一个 Pull Request
 
你可以贡献的内容
 
- 🐛 修复 bug
- ✨ 添加新功能
- 📚 完善文档
- 🎨 优化 UI/UX
- 🌐 多语言翻译
 
 
 
📄 许可证
 
本项目采用 MIT 许可证 开源，详情请查看 LICENSE 文件。
 
plaintext  
MIT License

Copyright (c) 2026 JERC-STUDIO

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.
 
 
 
 
💬 联系我们
 
- 🌐 服务器官网：https://jerc.studio
- 💬 QQ群：123456789
- 🎮 Discord：discord.gg/jerc
- 📧 邮箱：contact@jerc.studio
 
 
 
⭐ 支持我们
 
如果你觉得这个项目对你有帮助，请给我们一个 Star ⭐
 
你的支持是我们持续更新的动力！
 
 
 
📌 版权与署名声明
 
本面板由 JERC STUDIO 原创开发并开源
 
任何人在使用、修改、分发本面板时，必须保留以下版权信息：
 
- 页面底部版权标识： © 2026 JERC STUDIO  不可删除
- 项目介绍中需注明： 面板由 JERC STUDIO 制作 
- 禁止去除代码内的作者标识、禁止冒充原创
 
使用本项目即代表同意以上条款。
 
 
Made with ❤️ by Jerry