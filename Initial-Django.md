**Django開始準備動作**

# virtual environment a new environment

### #*************Virtual Environment Installation*************

pip install virtualenv


*build environment
virtualenv XXXXXXXX

example : 
virtualenv test_env



### #*************go to virtual environment*************

source XXXX/bin/activate

example:
source test_env/bin/activate




### #*************leave virtual environment*************

deactivate



### #*************安裝Django , 練習用*************

-練習使用的版本為1.7.1
pip install Django==1.7.1 

### #*************Django開啟project*************

django-admin.py startproject mysite

### #*************Run Http Server*************

cd mysite/
python manage.py runserver
url = http://127.0.0.1:8000/



### #*************Create a app*************

分別建立app
example:
python manage.py startapp restaurents
