# 华为云NPU快速部署指南

## 🚀 一键部署命令

在华为云ModelArts Notebook中复制粘贴执行：

```bash
# 1. 下载项目
cd /home/ma-user/work
wget https://github.com/Lifei6459/firefly-deepseek-npu/raw/main/firefly_npu_project.zip

# 2. 解压
unzip firefly_npu_project.zip

# 3. 一键部署
bash huawei_cloud_npu/deploy_npu.sh

# 4. 下载DeepSeek-R1-Distill-Qwen-7B模型（约14GB）
./download_model.sh

# 5. 开始训练
./start_training.sh
```

## ⏱️ 预计时间

- **下载项目**: 1分钟
- **环境部署**: 3分钟
- **模型下载**: 10-30分钟
- **训练完成**: 75分钟

## 📋 环境要求

- NPU规格: Ascend 910 (推荐32GB显存)
- 系统内存: 至少32GB
- 存储空间: 至少50GB
- 网络: 需要外网访问

## 🎯 成功标志

部署成功后应该看到：
- ✅ NPU环境检测通过
- ✅ 依赖安装完成
- ✅ 模型下载完成
- ✅ 训练开始运行

## 🆘 遇到问题？

查看项目内的详细文档：
- `huawei_cloud_npu/DEEPSEEK_7B_GUIDE.md`
- `huawei_cloud_npu/DETAILED_UPLOAD_STEPS.md`