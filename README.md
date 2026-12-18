# cdsnb

Blender 自动建模 Python 脚本。

这里会放用 Blender 的 Python 接口（`bpy`）程序化建模的脚本：批量生成物体、参数化调整尺寸、自动设置材质和灯光，以及批量渲染。

## 怎么用

1. 打开 Blender，在 Scripting 工作区打开脚本，或用命令行运行：
   `blender --background --python 脚本名.py`
2. 脚本开头的参数区可以改种子、数量、尺寸等数值，改完重新运行即可生成新的一版。

## 目录规划

- `scripts/`：建模脚本
- `renders/`：渲染输出（不提交到仓库）
