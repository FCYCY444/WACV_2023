# DA-Detect — 来源与导入状态

**当前状态：已导入实际源码快照。**

- 原仓库：https://github.com/jinlong17/DA-Detect
- 核查日期：2026-12-03
- 论文编号：W23-0296
- 研究方向：冠层图
- 许可：MIT (project README declaration; component notices retained)

## 许可说明

The pinned author README explicitly labels the project MIT and links the MIT license. The original maskrcnn-benchmark and EfficientDeRain notices both grant MIT redistribution rights. Keep the README, license text, original authors and all third-party notices; do not relicense the upstream components.

核查依据：

- https://github.com/jinlong17/DA-Detect/blob/3f1f0ff094a5ddce5cc7addc48433b5dc271389e/README.md
- https://github.com/jinlong17/DA-Detect/blob/3f1f0ff094a5ddce5cc7addc48433b5dc271389e/LICENSE_maskrcnn_benchmark
- https://github.com/jinlong17/DA-Detect/blob/3f1f0ff094a5ddce5cc7addc48433b5dc271389e/efficientderain-master/LICENSE

## 实际快照

- 上游分支：`main`
- 固定提交：`3f1f0ff094a5ddce5cc7addc48433b5dc271389e`
- 导入范围：整个仓库的已跟踪文件。指定子目录时，同时保留根目录文件。
- 已复制上游文件：466；其中代码文件：331。
- 上游源码按字节保留；未运行其安装、训练或其他程序。
- 超过 20 MiB 的文件、Git LFS 指针及对象、子模块和指向项目外部的软链接不在本快照内。
- 逐文件 SHA、实际省略项及统计：[`导入记录`](../import-reports/wacv2023-results/DA-Detect.json)。

## 原始输入清单（存档）

以下文字保留上传清单的原貌，其中“待下载”等历史描述不代表当前状态；以本页顶部及导入记录为准。

### 冠层图

W23-0296

Domain Adaptive Object Detection for Autonomous Driving Under Foggy Weather

- 检测域适应实现。查看训练配置中图像域、目标域和难样本安排。 [作者仓库](https://github.com/jinlong17/DA-Detect)
- 查看 [setup.py](https://github.com/jinlong17/DA-Detect/blob/main/setup.py)、[configs](https://github.com/jinlong17/DA-Detect/tree/main/configs)、[tools](https://github.com/jinlong17/DA-Detect/tree/main/tools)。[MIT](https://github.com/jinlong17/DA-Detect/blob/main/LICENSE_maskrcnn_benchmark)。
