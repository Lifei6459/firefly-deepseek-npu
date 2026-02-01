# 流萤角色训练项目 - DeepSeek-R1-Distill-Qwen-7B NPU版本

## 🎯 项目简介

这是一个基于DeepSeek-R1-Distill-Qwen-7B模型的流萤角色训练项目，专门适配华为云NPU环境。

### 主要特性
- ✅ 支持DeepSeek-R1-Distill-Qwen-7B (7B参数模型)
- ✅ 华为云NPU环境完全适配
- ✅ 优化的LoRA微调参数
- ✅ 一键部署脚本
- ✅ 完整的训练和对话系统

## 📦 快速开始

### 1. 下载项目
```bash
# 在华为云ModelArts Notebook中
cd /home/ma-user/work
wget https://github.com/Lifei6459/firefly-deepseek-npu/raw/main/firefly_npu_project.zip
```

### 2. 解压项目
```bash
unzip firefly_npu_project.zip
cd firefly_npu_project
```

### 3. 一键部署
```bash
bash huawei_cloud_npu/deploy_npu.sh
```

### 4. 下载模型
```bash
./download_model.sh
```

### 5. 开始训练
```bash
./start_training.sh
```

## 📊 性能参数

| 项目 | 规格 |
|------|------|
| 模型 | DeepSeek-R1-Distill-Qwen-7B |
| 参数量 | 7B |
| 推荐NPU | Ascend 910 (32GB) |
| 训练时间 | ~75分钟 (3轮) |
| 显存占用 | ~20GB |

## 📖 详细文档

解压后查看以下文档：
- `huawei_cloud_npu/QUICK_START.md` - 5分钟快速开始
- `huawei_cloud_npu/DEEPSEEK_7B_GUIDE.md` - 7B模型专用指南
- `huawei_cloud_npu/DETAILED_UPLOAD_STEPS.md` - 详细部署步骤

## 🔧 训练参数

针对7B模型优化的参数：
```yaml
batch_size: 1
gradient_accumulation: 16
learning_rate: 2e-5
epochs: 3
lora_r: 32
lora_alpha: 64
```

## 🆘 支持

如有问题，请查看项目内的详细文档或提交Issue。

## 📄 许可证

本项目仅供学习和研究使用。

---

**版本**: v1.0  
**更新时间**: 2026-02-01  
**适配环境**: 华为云ModelArts NPU