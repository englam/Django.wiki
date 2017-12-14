**Django開始準備動作**
<br><br>
# virtual environment a new environment

### #*************Virtual Environment Installation*************

pip install virtualenv


*build environment
virtualenv XXXXXXXX

example : 
virtualenv test_env <br><br>

### for python 3 <br><br>
virtualenv -p python3 envname


<br><br>
### #*************go to virtual environment*************

source XXXX/bin/activate

example:
source test_env/bin/activate



<br><br>
### #*************leave virtual environment*************

deactivate


<br><br>
### #*************安裝Django , 練習用*************

-練習使用的版本為1.7.1
pip install Django==1.7.1 

<br><br>
### #*************Django開啟project*************

django-admin.py startproject mysite

<br><br>
### #*************Run Http Server*************

cd mysite/
python manage.py runserver
url = http://127.0.0.1:8000/


<br><br>
### #*************Create a app*************

分別建立app
example:
python manage.py startapp restaurents

### #指定virtual 為python3

virtualenv Django_TDD_Environment

virtualenv -p python3 Django_TDD_Environment

<br><br>
### #*************pyenv with virtualenv*************
<br><br>*Create virtual env<br><br>
pyenv virtualenv 3.4.3 englam_test
<br><br>*Activate<br><br>
pyenv activate env_name 
<br><br>*Leave<br><br>
pyenv deactivate
<br><br>*Uninstall versions<br><br>
pyenv uninstall ttest
