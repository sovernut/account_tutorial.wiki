## Tutorial 2 
* กำหนด url
* สร้าง views
* เพิ่ม Account ผ่าน terminal/cmd
* เพิ่ม Account ผ่าน Admin
* สร้างหน้าแสดงรายชื่อบัญชีทั้งหมด และ หน้าแสดงรายละเอียดแต่ละบัญชี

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
ที่นี้เราจะสร้างฟังก์ชั่นที่ url ตัวข้างบนเรียกใช้ (views.index)

เข้าไปใน mysite/account/views.py ซึ่งเป็นส่วนที่ กำหนดว่าจะให้แสดงอะไร ในที่นี้ให้แสดงข้อความ This is Index
```python
from django.shortcuts import render
from django.http import HttpResponse

def index(request):
    return HttpResponse("This is Index")
```

ลองรันเซิฟเวอร์เพื่อดูผลลัพธ์ (ให้เปิด Browser แล้วเข้าไปที่ 127.0.0.1:8000/accountApp หรือตามลิงก์ที่ขึ้นตอนใช้คำสั่งด้านล่าง)
```python
python manage.py runserver
```

เมื่อเห็นหน้าเว็บที่ขึ้นว่า This is Index แปลว่าทำถูกแล้ววว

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

ตอนเปลี่ยนค่าจะต้องไปเปลี่ยนใน Total ให้สอดคล้องกับรายการที่เพิ่มเข้าไปด้วย เนื่องจ่ากไม่มีฟังก์ชั่นคำนวณ total จาก Transaction