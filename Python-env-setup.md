# 环境搭建(Mac os)

## 安装python3
brew install python3

## 安装virtualenv
sudo pip install virtualenv

## 安装virtualenvwrapper
sudo pip install virtualenvwrapper

## 配置默认引用virtualenvwrapper
编辑 ~/.bash_profile，加入如下脚本：

> _export WORKON_HOME=$HOME/.virtualenvs_
> _export VIRTUALENVWRAPPER_PYTHON=/usr/bin/python_

> _if [ -f /usr/local/bin/virtualenvwrapper.sh ]; then_
>     _source /usr/local/bin/virtualenvwrapper.sh_
> _fi_