
#Ryu導入   Ubuntu 16.04

```
sudo apt-get -y install libbz2-dev libreadline-dev libsqlite3-dev libssl-dev zlib1g-dev vim libnss3-tools build-essential python-dev python-pip openssl sqlite3 gcc make git

git clone https://github.com/yyuu/pyenv.git ~/.pyenv
```

~/.bashrcに以下を追加
```
export PYENV_ROOT=$HOME/.pyenv
export PATH=$PYENV_ROOT/bin:$PATH
eval "$(pyenv init -)"
```

```
source ~/.bashrc
pyenv install 3.5.2
pyenv global 3.5.2
pip install ryu
pip install tinyrpc
ryu-manager --version
```