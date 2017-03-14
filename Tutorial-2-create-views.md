## Tutorial 2 
* กำหนด url
* สร้าง views
* เพิ่ม Account ผ่าน terminal/cmd
* เพิ่ม Account ผ่าน Admin
* สร้างหน้าแสดงรายชื่อบัญชีทั้งหมด และ หน้าแสดงรายละเอียดแต่ละบัญชี

### กำหนด url
เข้าไปในไฟล์ mysite/urls.py เพื่อเพิ่ม url ให้ app ของเรา
```python
from django.conf.urls import url,include
from django.contrib import admin

urlpatterns = [
    url(r'^accountApp/', include('account.urls')), # เพิ่ม url ให้ app Account
    url(r'^admin/', admin.site.urls),
]
```
สร้างไฟล์ mysite/account/urls.py

ใน url จะมี parameter ดังนี้
regular expression , ฟังก์ชั่นที่จะเรียก , ชื่อ

regular expression คือ รูปแบบของคำที่เราต้องการจะหา 

^ หมายถึงจุดเริ่มต้น

$ หมายถึงจุดสิ้นสุด

ดังนั้น ^$ หมายถึง ว่าง 

```python
from django.conf.urls import url

from . import views

urlpatterns = [
    url(r'^$', views.index, name='index'),
]
```
### สร้าง views
ที่นี้เราจะสร้างฟังก์ชั่นที่ url ตัวข้างบนเรียกใช้ (views.index)

เข้าไปใน mysite/account/views.py ซึ่งเป็นส่วนที่ กำหนดว่าจะให้แสดงอะไร ในที่นี้ให้แสดงข้อความ This is Index
```python
from django.shortcuts import render
from django.http import HttpResponse

def index(request):
    return HttpResponse("This is Index")
```

ลองรันเซิฟเวอร์เพื่อดูผลลัพธ์ (ให้เปิด Browser แล้วเข้าไปที่ 127.0.0.1:8000/accountApp)
```python
python manage.py runserver
```

เมื่อเห็นหน้าเว็บที่ขึ้นว่า This is Index แปลว่าทำถูกแล้ววว
### สร้าง Account ผ่าน Terminal/cmd
ต่อมาเราจะสร้าง Account ผ่าน terminal ให้พิมพ์คำสั่งล่างนี้ลงไปใน terminal
```python
python manage.py shell
```
แล้วก็ตามด้านล่างนี้ 
```python
from account.models import Account,Transaction # import account , transaction
Account.objects.all() # ดู object ทั้งหมดของ Account
new_account = Account(account_name="YourName")  # สร้าง account ที่มีชื่อว่า YourName
new_account.save() # บันทึก Account ลง database
new_account.id # ดูไอดีของ Account
new_account.transaction_set.all() # see all transaction
a = Account.objects.get(pk=1) # get account by id

# คราวนี้เราจะใช้  a แทน new_account แล้ว เนื่องจากชี้ไปที่ object เดียวกัน
from django.utils import timezone
a.transaction_set.create(detail="bonus money",value=80,date=timezone.now()) # สร้าง Transaction ใน Account "YourName"
a.total = 80 # ทำการกำหนด จำนวนเงินทั้งหมดให้เป็น 80 ด้วย เนื่องจากค่า total ไม่สามารถเปลี่ยนเองได้
a.save() 
a.transaction_set.filter(detail__startswith='b') # ลอง filter transaction ที่ขึ้นต้นด้วยตัว b
```

จะเห็นว่าการเพิ่ม Account , Transaction ผ่าน Terminal นั้นมีความยุ่งยาก
### สร้าง Account ผ่าน Admin
ดังนั้นเราจะมาเพิ่มในหน้า Admin กัน
ให้เข้าไปที่ mysite/account/admin.py 
```python
from django.contrib import admin

# Register your models here.
from .models import Account,Transaction

admin.site.register(Account) # ทำให้ admin รู้จัก Account
admin.site.register(Transaction)
```
เสร็จแล้วก็สร้างไอดี admin ด้วยการพิมพ์ 
```python
python manage.py createsuperuser
```
จากนั้นกำหนดไอดีและพาสเวิร์ดตามต้องการ


เมื่อกำหนดเสร็จแล้วให้ runserver อีกครั้งด้วยคำสั่ง 
```python
python manage.py runserver
```
เข้าหน้า 127.0.0.1:8000/admin จากนั้นก็ทำการเพิ่มและลบ Account ได้เลย 

ตอน เพิ่ม-ลบ Transaction จะต้องไปเปลี่ยนใน Total ให้สอดคล้องกับรายการที่เพิ่มเข้าไปด้วย 

_เนื่องจ่ากไม่มีฟังก์ชั่นคำนวณ total จาก Transaction_

### สร้างหน้าแสดงรายชื่อบัญชีทั้งหมด (INDEX)
เข้าไปใน account/views.py 
```python
from django.shortcuts import render # import shorcut render เพื่อใช้ render template
from django.http import HttpResponse
from .models import Account,Transaction # import model Account และ Transaction

def index(request):
    account = Account.objects.order_by('-account_name') # เอา object ของ Account ทั้งหมดมา (เรียงโดย account_name)
    return render(request,"account/index.html",{"account":account}) # แสดงหน้า index.html และส่งค่า account ไปให้
```
ต่อไปสร้าง index.html ที่โค้ดด้านบนเรียกแสดงผล 

ให้เข้าไปที่ mysite/account แล้วสร้างโฟลเดอร์ชื่อ `templates` เข้าไปข้างในแล้วสร้างโฟลเดอร์ชื่อ account (ชื่อแอป) 

สร้างไฟล์ `index.html` และก้อปโค้ดด้านล่างลงไป

`{% for a in account %}` เป็นการวน loop เพื่อเอา object ของ Account ทั้งหมด

`{{ a }}` คือการแสดงชื่อบัญชี

```html
<ul>
{% for a in account %}
    <li>{{ a }}</li>
{% endfor %}
</ul>
```
เสร็จแล้วอาจจะลอง runserver เพื่อดูหน้าเว็บว่ามีรายการบัญชีขึ้นหรือยัง

### หน้าแสดงรายละเอียดแต่ละบัญชี (DETAIL)
จะสร้างหน้าใหม่ขั้นแรกให้เข้าไปที่ account/urls.py (mysite/account/urls.py)

ทำการเพิ่ม url ของหน้า detail 

`python(?P<account_id>[0-9]+), views.detail, name='detail'`

(?P<ชื่อตัวแปร>รูปแบบ) 

ชื่อตัวแปร คือ ชื่อตัวแปรที่จะส่งไปให้ฟังก์ชั่นที่จะเรียก (views.detail)

รูปแบบ หรือ regular expression ในที่นี้จะจับกับตัวเลข 0 ถึง 9 ตั้งแต่ 1 ตัวขึ้นไป
```python
from django.conf.urls import url

from . import views

urlpatterns = [
    url(r'^$', views.index, name='index'),
    url(r'^(?P<account_id>[0-9]+)$', views.detail, name='detail'),
]
```
เข้าไปใน account/views.py ไปเพิ่มฟังก์ชั่น detail โดยมี argument account_id เพิ่มขึ้นมาด้วย

`"account":account` คือส่งตัวแปร account ไปให้ detail.html (account นี้คือ account ที่ account_id)
```python
def detail(request,account_id):
    account = Account.objects.get(pk=account_id) # เอา Account ที่มีเลขไอดีคือ accound_id
    return render(request,"account/detail.html",{"account":account})
```
สร้างหน้า detail.html ใน mysite/account/templates/account
account.account_name คือแสดงชื่อ account
```html
<h1> Hello {{ account.account_name }}</h1>
```
จากนั้นเข้าไปที่ index.html เพื่อเพิ่มให้เวลาคลิกที่ชื่อบัญชีจะไปที่ลิงก์

`{% url 'detail' a.id  %}` หมายถึงไปเอา url ที่ชื่อว่า detail ใน urls.py มาโดยส่งค่า a.id ให้ด้วย (detail จะรับค่า account_id ด้วย)
```html
<ul>
{% for a in account %}
    <li><a href="{% url 'detail' a.id  %}">{{ a }}</a></li>
{% endfor %}
</ul>
```
เสร็จแล้วลองรันดูทีนึง ว่าสามารถกดไปหน้า detail ได้รึเปล่า 

โดยหน้า index จะมีหน้าตาประมาณนี้

![index](http://i.imgur.com/nyZ5X7K.jpg)

คราวนี้จะเพิ่มให้หน้า detail.html แสดงรายการบัญชีข้างใน 

`{% for detail_list in account.transaction_set.all %}` เพื่อวน loop หา trasnaction ทั้งหมดใน account
`{% if detail_list.value < 0 %}` คือการเช็คว่าค่าเงินน้อยกว่า 0 หรือไม่ ถ้าใช่จะให้แสดง

`<td></td><td style="color:red;">{{ detail_list.value }}</td>` ช่องว่าง แสดงค่าเงินเป็นสีแดง

ถ้าไม่ `<td style="color:9698ea;">{{ detail_list.value }}</td><td></td>` แสดงค่าเงินเป็นสีฟ้า ช่องว่าง
```html
<h1> Hello {{ account.account_name }}</h1>

<table>
{% for detail_list in account.transaction_set.all %}
    <tr><td>{{ detail_list.date }}</td><td>{{ detail_list.detail }}</td>
    {% if detail_list.value < 0 %} <td></td>
    <td style="color:red;">{{ detail_list.value }}</td>
    {% else %} 
    <td style="color:9698ea;">{{ detail_list.value }}</td><td></td>
    {% endif %}</tr>
{% endfor %}
</table>
```
จากนั้นทดสอบ runserver แล้วดูหน้า detail

จะหน้าตาประมาณนี้

![detail](http://i.imgur.com/A89uepZ.jpg)