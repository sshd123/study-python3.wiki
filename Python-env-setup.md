# 环境搭建(Mac os)

## 安装python3
brew install python3

## 安装virtualenv
sudo pip install virtualenv

## 安装virtualenvwrapper
sudo pip install virtualenvwrapper

## 配置默认引用virtualenvwrapper
编辑 ~/.bash_profile，加入如下脚本：

> `export WORKON_HOME=$HOME/.virtualenvs`

> `export VIRTUALENVWRAPPER_PYTHON=/usr/bin/python`

> `if [ -f /usr/local/bin/virtualenvwrapper.sh ]; then`

>     `source /usr/local/bin/virtualenvwrapper.sh`

> `fi`

## 使用virtualenv
virtualenv -p python3 testenv
mkvirtualenv testenv
workon testenv
deactivate
lsvirtualenv

参考文档：[virtualenvwrapper](https://virtualenvwrapper.readthedocs.io/en/latest/)
