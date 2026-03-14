# useful-tools-collection

`useful-tools-collection` 是一个 **Public** 仓库，用于长期收藏、整理和共享实用工具仓库。

## 仓库用途

- 集中管理常用工具，避免分散在多个收藏夹或笔记中
- 通过子模块方式引用上游仓库，便于统一浏览与维护
- 作为公开清单，方便团队协作和对外分享

## 已收录工具

| 工具仓库 | 类型 | 简要用途 |
| --- | --- | --- |
| [duoan/TorchCode](https://github.com/duoan/TorchCode.git) | PyTorch 练习平台 | 通过 Jupyter 题目和自动评测，练习从零实现 `softmax`、`attention`、`LayerNorm`、`GPT-2` 等核心模块，适合面试准备与基础能力训练。 |

## 目录结构

- `repos/`：所有已收录工具仓库（以 Git 子模块形式管理）

## 使用方式

```bash
git clone --recurse-submodules https://github.com/Yuanhong-Zheng/useful-tools-collection.git
```

若已克隆但未拉取子模块：

```bash
git submodule update --init --recursive
```
