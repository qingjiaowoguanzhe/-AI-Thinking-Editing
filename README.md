# AI思考剪辑 / AI Thinking Editing

项目版本：V0.1.1（开发预览）

面向 Windows 的 Codex 驱动 AI 视频剪辑工作流：原始视频 → FFprobe/FFmpeg → faster-whisper → Codex 内容分析 → 结构化剪辑计划 → Jianying Editor Skill → 剪映可编辑草稿。

## 当前进度

第一阶段 [基础环境检查与软件部署 V1.1.1](skills/video-clipping-environment-setup/SKILL.md) 已完成规则设计；本地运行、实时中断及回滚尚未完成验证。其余阶段待开发。

## 使用方法

将 `skills/video-clipping-environment-setup` 文件夹复制到本地 Codex skills 目录（例如 Windows 下 `%USERPROFILE%\.codex\skills`），启动 Codex 后调用 `$video-clipping-environment-setup`。先选择逐项许可或自动安装模式，再指定项目路径。

取消命令：`CANCEL_CURRENT`（取消当前操作）、`CANCEL_ALL`（全部取消）。本版本为纯指令型 Skill，不保证即时中断或完整回滚外部安装器副作用。请先在独立测试环境验证；不上传个人环境报告、模型、素材或密钥。

## 开发路线

1. 基础环境部署
2. 项目初始化
3. 视频预处理
4. 语音识别
5. 内容分析
6. 剪辑计划
7. 剪映接入
8. 完整联调

版本记录见 [CHANGELOG.md](CHANGELOG.md)。
