# GenTraceBench 中文用法

## 申请与下载

先在 https://huggingface.co/datasets/wli3221134/GenTrace 填写所属机构／身份和使用目的，等待人工批准。获批后，用同一账号的只读 token 登录即可下载，不需要写权限。不要把 token 放进公开代码或聊天记录。

```bash
pip install -U huggingface_hub
hf auth login
hf download wli3221134/GenTrace --repo-type dataset --local-dir GenTraceBench
python GenTraceBench/scripts/gentrace.py extract --root GenTraceBench
python GenTraceBench/scripts/gentrace.py stats --root GenTraceBench
```

辅助脚本需要 Python 3.10 或更新版本，不需要额外依赖。音频以每个变体一个 TAR 包的方式提供，解压到 `GenTraceBench/audio/`，保留原实验的相对目录和 WAV 字节，不重新压缩、重采样或裁剪。保留压缩包和解压后的文件，大约需要两倍的存储空间；这里的 TAR 是未压缩归档。

## 数据和划分

共 16 个变体、49,728 条合成语音。每个变体对应相同的 3,108 个源样本：1,088 个英文、2,020 个中文。

实际文件均为 24 kHz 单声道，共约 73.97 小时、16.06 GB 原始音频。全部通过解码检查，未发现解码后完全相同的重复音频。

原始划分保存在 `splits/train.txt`、`splits/valid.txt` 和 `splits/test.txt`，分别为 1,035、517、1,556 个源样本，未重新随机划分。

**Benchmark 不代表全部文件都是测试数据。** 论文只用五个基础生成器的数据训练取证模型，不用微调变体训练。

| 文件 | 应怎样使用 |
|---|---|
| `protocols/train.csv` | 5,175 条基础模型合成数据，用于训练 |
| `protocols/validation.csv` | 2,585 条基础模型合成数据，用于验证与模型选择 |
| `protocols/test.csv` | 24,896 条、覆盖全部 16 个变体，用于测试 |
| `protocols/unused.csv` | 17,072 条平行样本，未用于论文协议；不能混入训练集后再声称复现原协议 |

`metadata/samples.csv` 是完整清单。`prompt_split` 表示原始文本／提示样本划分；**实际训练和评测应看 `protocol_split`**。`prompt_id` 不是经过核验的说话人 ID，本版本不声称划分满足说话人互斥。

`metadata/variants.json` 给出论文名称、变体 ID 和原相对路径的对应关系。例如历史目录名 `Singnet2` 对应论文的 SingNet，`Emilia_Singnet2` 对应 Emilia+SingNet；MaskGCT 的 `Post-training` 目录对应 DPO。

## 读取音频清单

```python
import csv
from pathlib import Path

root = Path("GenTraceBench")
with (root / "protocols/test.csv").open(newline="") as f:
    test_samples = list(csv.DictReader(f))

sample = test_samples[0]
wav_path = root / "audio" / sample["path"]
family_id = int(sample["family_id"])
variant_id = sample["variant_id"]
```

读取波形可安装 `soundfile` 后使用 `soundfile.read(wav_path)`。发布文件保留原采样率；论文取证网络使用 16 kHz，应在模型输入时按需重采样。

## 三个任务分别怎么用

1. **二分类检测**：合成语音标签为 1，真人语音标签为 0。训练使用基础模型训练清单与对应真人录音。**当前发布包不包含真人录音和参考音频**，需要自行从 Seed-TTS Eval 官方来源获取，并核对样本对应关系；不能只用合成语音声称完成真实／伪造二分类评测。具体见 [SOURCE_NOTES.md](SOURCE_NOTES.md)。
2. **闭集溯源**：固定五类标签：CosyVoice2=0、F5-TTS=1、FlexiVoice=2、MaskGCT=3、Vevo2=4。微调变体仍属于原家族。例如 CosyVoice2 SFT 的标签还是 0，不是新增一类。按变体分别报告准确率。
3. **开放集验证**：判断两组音频的生成来源关系，不能把五类家族标签和 16 个生成条件的标签混为一谈。明确正负样本定义、注册／查询采样方式、每组条数和打分方法。论文对每侧 N 条音频的嵌入取平均后做余弦打分，报告 EER。**本版本不包含论文历史运行的随机配对清单或训练好的取证模型**；重新采样得到的结果不能称为与论文逐项精确复现。应固定并保存自己的配对清单，按协议避免注册／查询音频重复。

论文 Table 1 的早期训练结果与后续验证集选模结果使用不同 checkpoint，不能只保持数据相同就将它们混在一起比较。

## 文件完整性

```bash
# 抽查 100 条原始音频
python GenTraceBench/scripts/gentrace.py verify --root GenTraceBench --sample 100

# 检查全部音频
python GenTraceBench/scripts/gentrace.py verify --root GenTraceBench
```

发布时已对所有合成音频做解码和哈希检查。实际采样率、总时长、重复音频检查结果保存在 `metadata/release.json`。原始波形和划分没有为通过检查而被静默修改。

更多选择性下载示例和字段定义见 [USAGE.md](USAGE.md)。
