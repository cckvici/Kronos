# Kronos模型重现说明

## 环境限制问题

在当前环境中尝试重现Kronos预测示例时遇到了磁盘空间不足的问题。

### 问题详情

- **错误**: `OSError: [Errno 28] No space left on device`
- **原因**: PyTorch和CUDA库需要大量磁盘空间（约3-4GB），而当前环境只有约3.3GB可用空间
- **已安装的包**: numpy, pandas, matplotlib, einops, huggingface_hub, tqdm, safetensors等
- **缺失的包**: torch (PyTorch)

### 所需磁盘空间估算

- torch with CUDA支持: ~2.5GB
- 所有CUDA库: ~2-3GB
- 总计需要: 至少 5-6GB 可用空间

## 解决方案

### 选项1: 在本地环境运行（推荐）

在您自己的机器上运行，确保有足够的磁盘空间：

```bash
# 1. 克隆仓库
git clone https://github.com/shiyu-coder/Kronos.git
cd Kronos

# 2. 安装依赖
pip install -r requirements.txt

# 3. 运行预测示例
cd examples
python prediction_example.py
```

### 选项2: 使用CPU版本的PyTorch

如果您不需要GPU加速，可以安装CPU版本的PyTorch（较小）：

```bash
# 安装CPU版本的torch（约200MB vs 900MB）
pip install torch --index-url https://download.pytorch.org/whl/cpu

# 修改prediction_example.py中的device参数
# 将 device="cuda:0" 改为 device="cpu"
```

### 选项3: 使用Google Colab或其他云平台

使用具有更多磁盘空间的云平台：
- [Google Colab](https://colab.research.google.com/) - 免费，提供GPU
- [Kaggle Notebooks](https://www.kaggle.com/) - 免费，提供GPU
- AWS/Azure/GCP - 付费选项

## 示例代码说明

`examples/prediction_example.py` 展示了如何：

1. **加载模型和Tokenizer**
   ```python
   tokenizer = KronosTokenizer.from_pretrained("NeoQuasar/Kronos-Tokenizer-base")
   model = Kronos.from_pretrained("NeoQuasar/Kronos-small")
   ```

2. **准备数据**
   - 使用历史K线数据（open, high, low, close, volume, amount）
   - 设置lookback窗口（默认400个时间步）
   - 设置预测长度（默认120个时间步）

3. **生成预测**
   ```python
   pred_df = predictor.predict(
       df=x_df,
       x_timestamp=x_timestamp,
       y_timestamp=y_timestamp,
       pred_len=pred_len,
       T=1.0,          # Temperature
       top_p=0.9,      # Nucleus sampling
       sample_count=1  # 预测路径数量
   )
   ```

4. **可视化结果**
   - 绘制close价格预测 vs 实际值
   - 绘制volume预测 vs 实际值

## 数据格式

输入CSV文件需要包含以下列：
- `timestamps`: 时间戳（datetime格式）
- `open`: 开盘价
- `high`: 最高价
- `low`: 最低价
- `close`: 收盘价
- `volume`: 交易量
- `amount`: 交易额

示例数据位于: `examples/data/XSHG_5min_600977.csv`

## 预期输出

成功运行后，您将看到：
1. 控制台输出预测数据的前几行
2. 一个包含两个子图的matplotlib图表：
   - 上图: Close价格预测 vs 实际值
   - 下图: Volume预测 vs 实际值

## 模型信息

- **使用的模型**: Kronos-small (24.7M参数)
- **使用的Tokenizer**: Kronos-Tokenizer-base
- **Context长度**: 512
- **任务**: 金融时间序列预测（K线预测）

## 相关资源

- [Kronos GitHub仓库](https://github.com/shiyu-coder/Kronos)
- [Kronos论文](https://arxiv.org/abs/2508.02739)
- [Hugging Face模型](https://huggingface.co/NeoQuasar)
- [在线Demo](https://shiyu-coder.github.io/Kronos-demo/)

## 故障排除

如果遇到其他问题：

1. **内存不足**: 减少lookback或pred_len
2. **找不到模型**: 检查网络连接，模型会从Hugging Face自动下载
3. **数据格式错误**: 确保CSV格式正确，时间戳列名为'timestamps'
