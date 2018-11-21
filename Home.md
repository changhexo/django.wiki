### 虚拟环境：(CentOS7, Python3.6.1)
    pip install virtualenv # 安装虚拟环境
    pip install virtualenvwrapper # 安装虚拟环境扩展包

    安装虚拟环境包装器的目的是使用更加简单的命令来管理虚拟环境。
    修改用户家目录下的配置文件.bashrc,添加如下内容：
    vim .bashrc
    # 指定虚拟环境存储路径：
    export WORKON_HOME=$HOME/.virtualenvs
    export PROJECT_HOME=$HOME/env____
    # which python3 查询 pyton3 路径，填写在下方：
    VIRTUALENVWRAPPER_PYTHON=/usr/local/bin/python3
    source /usr/local/bin/virtualenvwrapper.sh

    创建python3虚拟环境的命令如下：
    mkvirtualenv -p python3 虚拟环境名称
    mkvirtualenv -p python3 py_django

    进入虚拟环境：
    workon 虚拟环境名称
    workon py_django

    退出虚拟环境:
    deactivate

    删除虚拟环境：(删除之前，需要先退出虚拟环境)
    rmvirtualenv 虚拟环境名称
    rmvirtualenv py_django

    虚拟环境里的一些操作：
    虚拟环境里安装包不能用 sudo，否则会安装在真实环境
    workon py_test
    (py_test) [root@localhost ~]
    pip install django==1.8.2

    pip list 查看包
    (py_test) [root@localhost ~]# pip list
    Package    Version
    ---------- -------
    pip        18.1   
    setuptools 40.6.2 
    wheel      0.32.2

    pip freeze 查看包
    (py_test) [root@localhost ~]# pip freeze
    Django==1.8.2
