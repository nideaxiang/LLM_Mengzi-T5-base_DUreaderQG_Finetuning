# T5 中文问答生成模型训练项目

## 项目概述
本项目基于 Mengzi-T5-base 模型，针对中文问答生成任务进行微调训练。通过将上下文和问题拼接作为输入，训练模型生成准确的答案。项目包含了完整的数据处理、模型训练、评估和预测流程。

## 主要功能
1. **数据处理**：加载和处理中文问答数据集，构建适合T5模型的输入格式
2. **模型训练**：使用 Hugging Face Transformers 训练 T5 模型
3. **模型评估**：使用 BLEU 分数评估模型性能
4. **结果可视化**：生成训练损失和评估指标的可视化图表
5. **测试预测**：在测试集上进行预测并保存详细结果

## 数据集
- **数据格式**：每条数据包含 context（上下文）、question（问题）、answer（答案）和 id
- **数据量**：训练集 4000 条，测试集 1000 条（可调整）
- **数据示例**：
  ```json
  {
    "context": "第35集雪见缓缓张开眼睛...",
    "answer": "第35集", 
    "question": "仙剑奇侠传3第几集上天界",
    "id": 0
  }
  ```

## 模型架构
- **基础模型**：langboat/mengzi-t5-base（中文T5模型）
- **输入格式**：`"问题：{question} 上下文：{context}"`
- **输出格式**：直接生成答案文本

## 训练配置
- **学习率**：2e-5
- **批次大小**：4
- **训练轮数**：3
- **最大序列长度**：128
- **优化器**：AdamW
- **学习率调度**：线性调度

## 评估指标
使用 BLEU 分数进行评估：
- BLEU-1：衡量一元语法匹配
- BLEU-2：衡量二元语法匹配  
- BLEU-3：衡量三元语法匹配
- BLEU-4：衡量四元语法匹配

## 训练结果
### 未微调前的基准性能：
- BLEU-1: 0.0292
- BLEU-2: 0.0221
- BLEU-3: 0.0156
- BLEU-4: 0.0117

### 微调后最佳性能（第2轮）：
- BLEU-4: 0.5042
- 模型已保存至：`./model/best_model_bleu_0.5042`

## 文件结构
```
├── data/
│   ├── train.json      # 训练数据
│   └── dev.json        # 开发/测试数据
├── model/              # 保存的模型
│   ├── best_model_bleu_0.5042/
│   └── convergence_plot.png
├── main.ipynb         # 主训练代码
├── predictions_detailed.txt  # 测试集预测结果
└── README.md          # 项目说明文档
```

## 使用方法

### 1. 环境准备
```bash
# 安装依赖
pip install torch transformers nltk matplotlib tqdm
```

### 2. 数据准备
将训练数据放在 `data/train.json`，测试数据放在 `data/dev.json`

### 3. 运行训练
直接运行 `main.ipynb` 中的所有单元格，或按以下步骤：

```python
# 加载数据
traindata = DUreaderQG('data/train.json', max=4000)
testdata = DUreaderQG('data/dev.json', max=1000)

# 创建数据加载器
train_dataloader = DataLoader(traindata, batch_size=4, shuffle=True, collate_fn=collate_fn)
eval_dataloader = DataLoader(testdata, batch_size=4, shuffle=False, collate_fn=collate_fn)

# 开始训练（代码会自动进行）
```

### 4. 使用训练好的模型进行预测
```python
model_path = "./model/best_model_bleu_0.5042"
test_predictions(eval_dataloader, model_path=model_path)
```

## 关键特性
1. **内存友好**：支持限制加载数据量，保护显存
2. **自动保存最佳模型**：基于 BLEU-4 分数自动保存最佳模型
3. **详细日志**：每50步展示训练示例，监控训练进展
4. **完整评估**：计算多个 BLEU 分数，全面评估模型性能
5. **可视化分析**：生成训练损失和 BLEU 分数变化图

## 注意事项
1. 需要 GPU 环境以获得较好的训练速度
2. 数据格式需要严格符合 JSON 格式
3. 训练过程中会删除旧的最佳模型，只保留最新的最佳模型
4. 预测结果会详细保存到 `predictions_detailed.txt`

## 性能提升
通过微调，模型性能显著提升：
- BLEU-4 从 0.0117 提升到 0.5042（提升约43倍）
- 模型学会了从上下文中提取准确答案
- 在数字、实体等关键信息上表现良好

## 扩展方向
1. 增加更多训练数据
2. 尝试不同的模型架构
3. 加入更多的数据增强技术
4. 优化解码策略（beam search参数调整）
5. 加入更多的评估指标（ROUGE, METEOR等）

## 作者: 理塘来的编程丁真

## 许可证
本项目仅供学习和研究使用
