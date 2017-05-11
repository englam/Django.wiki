### #使用Django 內建login and logout

<br>
login.html要放在templates -> registration 目錄底下

一開始用login的設定方法, 修改urls.py

from views import index

from django.contrib.auth.views import login, logout

* url(r'^accounts/login/', login),  ---對應login page

* url(r'^accounts/profile/', index), ---因為default的index是指到accounts/profile/, 所以把index加到這邊


<br><br>
### #Login方法

login.html 裡面的form http post的使用說明

<form action="{% url 'django.contrib.auth.views.login' %}" method="post">{%csrf_token%}

%url% 這邊指的是Django會查出視圖對應的URL

django.contrib.auth.views.login = /accounts/login/ 的位置

<br><br>
### #Mtehod 1

如果不用上面的url(r'^accounts/profile/', index)的方法，

可以改settings.py

加入：

LOGIN_REDIRECT_URL = '/index/'

這樣子login後，會直接指向到/index/這個資料位置

<br><br>
### #Mtehod 2
第二種方法，可以在 login.html加入下面的參數，重導URL, 

URL= login函式的變量, (應該是accounts/profile/ -----不確定)

<input type="hidden" name="next" value="{{next}}"

<br><br>
### #Mtehod 3
第三種方法，可以用GET方法，重導, 在login.html,

改變它的<form action="{% url 'django.contrib.auth.views.login' %}" method="post">{%csrf_token%}

改成<form action="{% url 'django.contrib.auth.views.login' %}?next=/index/" method="post">{%csrf_token%}

<br><br>
### #logout
default 會指向admin的logout，所以在urls.py要加上url(r'^admin/', include(admin.site.urls)),

如果要用自己的頁面要去設定，目前這邊沒有設定logout page


<br><br>
### #建立login User方法

sql add user

python manage.py shell

from django.contrib.auth.models import User

user = User.objects.create_user('cisco', 'lennon@thebeatles.com', 'cisco')

user.last_name = 'Lennon'

user.save()

exit()