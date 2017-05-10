### #####這邊主要是在敘述怎麼用HTTP POST,利用Comment當Example########

如果要copy project的話, 

settings.py需要自己修改，盡量不要copy

check wsgi.py 

其他的檔案基本上都可以copy過去， 就可以run了

### ########基本的設定Comment, HTTP POST########

1. 增加comment到 urls.py

2. 在restaurants_list.html加一個 評論的連結

3. models.py增加一個新的model Comment

4. 加一個新的comments.html在restaurants -> templates

5. 在views定義 comment, POST的用法 ,

def comment(request,id): (可以參考原始碼)

6. Django裡面 有限定csrf token要開啟 ，POST才有作用

所以在comment.html的 POST位置要加上{%csrf_token%}

測試：

http://127.0.0.1:8000/comment/1/


### ########Form 的方法設定Comment, HTTP POST########

1. 先在restaurants裡面建立 form.py

2. 將參數寫入, 可參考form.py

3. python manage.py shell (自我練習form的使用方法)

   輸入 from restaurants.form import CommentForm

   輸入 f= CommentForm()

   顯示格式的方式 ， 這個用法可以讓裡面的參數變成我們想要的html格式

   print (f)

   f.as_p()

   f.as_table()

   f.as_ul()

4. 增加comment2到 urls.py

5. 測試form的Comment寫法

    http://127.0.0.1:8000/comment2/1/ 用form的寫法 簡潔多了


### ########Cookie and Session########

### #**********Session 自己測試方法********************

python manage.py shell

from django.contrib.sessions.models import Session

s = Session.objects.all()[0]

s.expire_date

s.session_data

s.get_decoded()

### #設定views.py

def set_c 是設定cookie的方法

def get_c 是得到cookie的方法

def use_session 是設定session的方法

def session_test 是得到session number的方法






