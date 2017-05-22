### #自己寫Login and Logout的範例

<br><br>
### #templates

新增index.html 跟 login.html 練習使用 （可參考原始碼)

在settings.py裡面要加入
TEMPLATE_DIRS = (os.path.join(BASE_DIR, 'templates'),)

<br><br>


### #設定url.py

這邊的用法是我們自己定義的login and logout

from views import login, index, logout

  url(r'^accounts/login/', login),
  url(r'^accounts/logout/', logout),
  url(r'^index/', index),

對應到 templates裡面的: login.html, index.html

<br><br>
### #設定views.py

加入login, index, logout模組 （可參考原始碼)

def login(request):

def index(request):

def logout(request):

### #建立login User方法

sql add user

python manage.py shell

from django.contrib.auth.models import User

user = User.objects.create_user('cisco', 'lennon@thebeatles.com', 'cisco')

user.last_name = 'Lennon'

user.save()

exit()
