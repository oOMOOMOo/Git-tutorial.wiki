## BasicUnix commands
### Interface
### Tutorial
1. ls
-a
2. clear
3. cd
~  
..
\
4. mkdir
5. rmdir
6. rm
7. cp
8. mv
9. cat
10. nano/vim
11. exit

## Conda
### Anaconda vs. Miniconda vs. Miniforge
#### Anaconda
Python+conda+meta package

安装初期花费更多时间下载

有UI界面

#### Miniconda
Python+conda

后期花更多时间单独安装

#### Miniforge
基本同 Miniconda

### Channels
conda channels (源) 是 packages 存储的位置 也即是你是从哪个来源下载这个包，对应到conda内部处理则是下载文件的链接

因为不同源会有相同名字的包，因此必须指定来源

Miniforge 使用`conda-forge` 作为默认 channel，而 Miniconda 使用`anaconda.org` 作为默认channel