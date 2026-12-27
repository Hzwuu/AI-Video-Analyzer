# AI-Video-Analyzer

这是一个练习 Python 数据处理、SQLite 和 FastAPI 的阶段性学习项目。输入是本地 JSON 中的播放量、点赞数和评论数。项目采用固定规则评分，尚未接入 AI 模型、Vue 前端或 MySQL。

## 两种运行方式

| 入口 | 功能 |
| --- | --- |
| [命令行演示](demo.py) | 创建示例用户，读取视频数据并评分，将用户、视频和报告写入内存 SQLite，再关联查询并按得分从高到低打印结果。连接关闭后数据清空。 |
| [FastAPI 服务](main.py) | 当前唯一的业务接口 `GET /videos` 返回 [视频样例](data/videos.json) 中的全部记录。评分和报告查询只在命令行演示中执行。 |

[评分函数](video_analyzer.py) 将点赞率和评论率相加后乘以 100，分母取播放量和 1 中的较大值，结果保留两位小数。得分达到 10 标为「爆款」，达到 3 且低于 10 标为「一般」，其余标为「待优化」。这些标签仅用于演示规则分级，无法预测视频未来的表现。

## 本地运行

需要 Python 3.12 或更高版本。在仓库根目录运行 `python -m venv .venv` 创建虚拟环境，然后按系统激活。

- Windows PowerShell 运行 `.\.venv\Scripts\Activate.ps1`。
- macOS 或 Linux 的 bash、zsh 运行 `source .venv/bin/activate`。

安装依赖并运行命令行演示。

```bash
python -m pip install -r requirements.txt
python demo.py
```

要查看原始视频列表，可单独启动本地服务。

```bash
python -m uvicorn main:app
```

在浏览器中访问 视频列表 `http://127.0.0.1:8000/videos` 或 交互式接口文档 `http://127.0.0.1:8000/docs`。按 `Ctrl+C` 停止服务。

## 开发检查

[现有单元测试](tests/test_user_manager.py) 主要覆盖用户管理逻辑。执行以下命令可以运行测试与代码检查。

```bash
python -m pip install -r requirements-dev.txt
python -m pytest tests/test_user_manager.py
python -m ruff check .
```
