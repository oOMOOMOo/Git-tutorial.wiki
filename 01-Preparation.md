## Install Git
## GitHub
## Windows git setup and base configuration
## Other configurations
1. VScode (Recommand)
  [安装VScode](https://code.visualstudio.com/)--(
2. Anaconda
3. Jupyter Notebook/Lab
    1. Jupyter Lab
        1. 安装软件
            - pip 安装  
              `pip install jupyter lab`
            - conda 安装  
              `conda install jupyterlab # 安装`  
              `conda update jupyter_core jupyter_clinet #升级内核 和 客户端`  
              `#Lab 包含 Notebook,是Notebook的下一代用户界面`
        2. 安装Nood.js -用以安装Lab扩展
            - conda 安装  
             `conda install -c conda-forge nodejs`
            - Homebrew (Mac OS X)  
             `brew install node`
            - 下载安装
              [Node.js website](https://nodejs.org/en/)
    2. Jupyter Notebook

4. Git in Jupyter Lab
  - 前置条件
    - JupyterLab (version 1.x or 2.x)
    - Git (version >= 2.x)
  - 安装
    1. pip  
      `pip install --upgrade jupyterlab jupyterlab-git`

      `jupyter lab build`

    2. conda  
      `conda install -c conda-forge jupyterlab jupyterlab-git`

      `jupyter lab build`

5. Jupytext
  - 安装
    1. pip  
      `pip install jupytext --upgrade`
    2. conda  
      `conda install jupytext -c conda-forge`

6. Git in VScode
