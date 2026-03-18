# 即梦视频提示词生成器

> 为即梦 Seedance 2.0 打造的专业级多模态视频提示词生成工具

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)](https://github.com/yourusername/jimeng-prompt-generator)

## ✨ 特性

- **🎬 多模态支持** - 图 + 视频 + 音频 + 文本组合输入
- **🔍 智能风险检测** - 自动识别并预警常见生成问题
- **🎨 专业级输出** - 符合影视工业标准的提示词
- **📋 场景模板** - 内置电商、短剧、仙侠等专用策略
- **⚡ 引导式交互** - 分析需求 → 询问确认 → 输出结果

## 🚀 快速开始

### 30秒上手

```
用户输入 → 需求分析 → 询问确认 → 输出提示词
```

### 5步生成专业提示词

1. **描述想法** - 告诉我你想生成什么视频
2. **确认细节** - 我会询问必要信息（时长、比例、风格等）
3. **提供素材**（可选）- 上传参考图/视频/音频
4. **智能生成** - 获得1-3个版本的提示词
5. **风险预警** - 自动检测并提示潜在问题

### 示例

```markdown
用户: 帮我生成一个武者对剑的视频

我: 需要确认以下内容：
1. 角色服饰：保留原图服饰还是设计武术服饰？
2. 场景环境：晴天竹林、雨天竹林，还是雾气弥漫？
3. 视频时长：几秒？比例是横屏(16:9)还是竖屏(9:16)？

用户: 8秒，横屏，雾气弥漫的竹林

我: [生成专业提示词 + 风险预警]
```

## 📚 文档导航

### 新手必读
- **[5分钟快速上手](examples/quickstart/5分钟上手.md)** - 零基础入门教程 ⭐
- **[主技能文件](skill.md)** - 完整的14步工作流程

### 实战示例
- **[基础示例](examples/basic/)** - 简单场景生成案例
  - [武侠对剑](examples/basic/武侠对剑.md) - 分镜场景生成
  - [电商产品](examples/basic/电商产品.md) - 产品展示视频
- **[高级示例](examples/advanced/)** - 复杂场景处理
  - [复杂打斗](examples/advanced/复杂打斗.md) - 高密度动作场景

### 进阶专题
- **[角色一致性](skill.md#4-角色一致性检测与素材引用)** - 保持角色不跑偏
- **[风险检测手册](references/risk-detection.md)** - 避免常见错误
- **[导演式统筹](skill.md#11-导演式全局统筹新增且重要)** - 专业级技巧

### 参考资源
- **[风格词库](references/styles.md)** - 色彩、光影、质感词汇
- **[场景策略](references/scenario-strategies.md)** - 电商/短剧/仙侠专用
- **[模板库](references/templates.md)** - 完整提示词模板
- **[高级技术](references/advanced-techniques.md)** - 特效、运镜、帧率

## 🎯 适用场景

| 场景 | 说明 | 推荐文档 |
|------|------|----------|
| **多模态视频创作** | 图+视频+音频组合 | [Seedance 2.0 实战](references/seedance-examples.md) |
| **角色更替编辑** | 替换图中人物 | [角色编辑模板](references/templates.md#角色编辑) |
| **分镜脚本** | 多画面叙事 | [分镜设计指南](references/storyboard-guide.md) |
| **品牌展示** | 产品VI包装 | [电商/广告策略](references/scenario-strategies.md) |
| **产品展示** | 电商短视频 | [产品展示模板](references/templates.md#产品展示) |

## 💡 核心优势

### 1. 智能素材判断
```
用户未提供素材 → 纯文本提示词（完整独立）
用户提供首帧图   → 首尾帧入口
用户提供视频    → 全能参考入口
```

### 2. 角色一致性保证
- 自动检测角色参考图
- 生成一致性声明
- 避免角色"跑偏"

### 3. 八大风险检测
- 容量与引用检测
- 动作复杂度检测
- 多人物交互检测
- 穿模风险检测
- 场景逻辑一致性检测
- 动作-特效-环境互动检测
- 逻辑与物理检测
- Seedance 2.0特定风险

## 🔧 技术参数

### Seedance 2.0 限制
- **图片**：最多9张
- **视频**：最多3段
- **音频**：最多3段
- **总输入**：最多12个文件
- **单次时长**：最长15秒

### 支持的输出规格
| 分辨率 | 帧率 | 比例 |
|--------|------|------|
| 1080P / 4K / 8K | 24fps / 30fps / 60fps | 9:16 / 16:9 / 1:1 |

## 📖 使用示例

### 示例1：纯文本生成
```markdown
用户: 生成一个橘猫晒太阳的15秒视频

输出:
一只橘猫在阳台晒太阳，缓慢伸懒腰，镜头缓慢推进，
治愈风，1080P，9:16，8秒
```

### 示例2：多模态组合
```markdown
用户: 上传了首帧图和参考视频

输出:
@图1为首帧画面风格，参考@视频1的打斗动作节奏，
配合@音频1的快节奏剪辑...
```

### 示例3：角色一致性
```markdown
用户: 让图片里的小朋友在竹林里练武

输出:
主角由@图1图中小朋友出演武者，他身穿古风武者短打服饰，
眼神凌厉表情冷冽，身姿挺拔，扎着马尾...
```

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

### 贡献指南
1. Fork 本项目
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启 Pull Request

### 开发规范
- 遵循现有文档格式
- 保持术语一致性
- 添加必要的示例
- 更新 CHANGELOG.md

## 📝 更新日志

### v1.0.0 (2025-02-25)
- ✨ 初始版本发布
- ✅ 支持 Seedance 2.0 多模态输入
- ✅ 完整风险检测系统
- ✅ 11个参考文档
- ✅ 场景专用策略

## 📄 许可证

本项目采用 [MIT License](LICENSE) 开源协议。

## 🙏 致谢

- 即梦 Seedance 2.0 团队
- 所有贡献者和用户

## 📮 联系方式

- **Issues**: [GitHub Issues](https://github.com/yourusername/jimeng-prompt-generator/issues)
- **讨论**: [GitHub Discussions](https://github.com/yourusername/jimeng-prompt-generator/discussions)

---

<div align="center">

**如果这个项目对你有帮助，请给个 ⭐️**

Made with ❤️ by AI Video Community

</div>
