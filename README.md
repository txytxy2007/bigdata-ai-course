# 大数据与人工智能 课程仓库

本仓库用于存放《大数据与人工智能》课程的学习代码、作业与笔记。

## 目录结构

```
bigdata-ai-course/
├── README.md            # 仓库说明（本文件）
├── .gitignore           # Git 忽略规则（自动忽略缓存/临时文件）
├── week01/              # 按周存放课程代码，如 week01、week02 ...
├── scripts/             # Python 脚本（.py）
├── notebooks/           # Jupyter 笔记本（.ipynb）
├── notes/               # 课堂笔记
├── assignments/         # 课程作业
├── labs/                # 实验代码
└── data/                # 数据文件
```

## 日常使用流程（Git 三步曲）

每次提交代码都遵循以下三步：

```bash
git add .                  # 1. 把改动加入暂存区
git commit -m "提交说明"    # 2. 提交到本地仓库
git push                   # 3. 推送到 GitHub
```

## 环境信息

| 工具 | 版本 | 说明 |
| --- | --- | --- |
| Git | 2.55.0 | 版本控制 |
| Python | 3.12 / 3.13 | 运行环境 |
| VSCode | 1.136.0 | 编辑器，已装中文语言包与 Jupyter 扩展 |

pip 已配置清华镜像源，安装依赖更快：

```bash
pip config set global.index-url https://mirrors.tuna.tsinghua.edu.cn/pypi/web/simple
```

## 快速开始

```bash
# 运行 Python 脚本
python scripts/01.py

# 执行 Jupyter 笔记本（也可在 VSCode 中直接打开 notebooks/01.ipynb）
python -m jupyter nbconvert --to notebook --execute --inplace notebooks/01.ipynb
```

## 说明

- 创建人：txytxy2007
- 用途：个人课程学习仓库
