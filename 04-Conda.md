## 命令

### 环境

- 创建环境
  - conda create --name 环境名称 pytohn==3.9

- 查看环境
  - conda info --envs
  - conda env list

- 激活环境
  - conda activate 环境名

- 关闭环境
  - conda deactivate
- 导出环境
  - conda env export > name.yaml
- 导入环境
  - conda env create -f name.yaml
- 复制环境
  - conda create -n new_name --clone e_name
- 删除环境
  - conda remove --name e_name --all



### 安装包

- 查看
  - conda list

- 安装

  - conda install -c conda-forge jupyterlab

  - conda install -c conda-forge jupytext

  - conda install matplotlib numpy

- 删除
  - conda uninstall xx

- 更新

  - conda update conda  #更新conda

  - conda update --all   #更新所有包

  - conda update package #更新指定包



安装包用 conda 比较省事，且不会影响本地原有的 python 环境。