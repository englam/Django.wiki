### #Ubuntu Pyenv Installation

1.sudo apt-get install curl git-core gcc make zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev libssl-dev

2.curl -L https://raw.github.com/yyuu/pyenv-installer/master/bin/pyenv-installer | bash

3.gedit ~/.bashrc

add commands as below:
<br><br>

export PYENV_ROOT="${HOME}/.pyenv"

if [ -d "${PYENV_ROOT}" ]; then

    export PATH="${PYENV_ROOT}/bin:${PATH}"

    eval "$(pyenv init -)"

fi

<br><br>
4.source ~/.profile

5.pyenv install 3.5.1

commands:

pyenv -- help

pyenv versions

local for local system

global for all systems

shell , if reboot server, pyenv will become previous version

pyenv local 3.5.1

refer to

http://fgimian.github.io/blog/2014/04/20/better-python-version-and-environment-management-with-pyenv/


### #pyenv create virtualenv environment

1. Make sure python versions are installed if you want to use.

2. Example for python 3.4.3

3. pyenv virtualenv 3.4.3 englam_virtual

4. pyenv local englam_virtual

### #pyenv delete virtualenv environment

1. pyenv uninstall englam_virtual

2. pyenv versions
