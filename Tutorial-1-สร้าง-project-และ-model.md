สำหรับ tutorial แรกจะเป็นการเริ่มต้นสร้างโปรเจ็คและโมเดลครับ

โมเดลเหมือนที่เก็บข้อมูล เช่น โมเดลบัญชี ก็สามารถเก็บชื่อบัญชี จำนวนเงินทั้งหมด ได้

### ทำการสร้างโปรเจ็ค

ให้พิมพ์คำสั่งนี้ลงใน terminal หรือ cmd ในโฟลเดอร์ที่ต้องการสร้าง project
```python
django-admin startproject mysite
```
จะได้โฟลเดอร์ขึ้นมาอันนึงชื่อ mysite ซึ่งตรงนี้สามารถตั้งชื่อได้ตามใจชอบ

จากนั้นทำการสร้าง app ที่ชื่อว่า account 
```python
python manage.py startapp account
```

### ทำการสร้าง model เพื่อใช้เก็บข้อมูล (mysite/account/models.py)
* Account เก็บชื่อบัญชี (account_name) และเก็บค่าเงินทั้งหมด (total)
* Transaction เก็บ รายละเอียด , จำนวนเงิน , วันที่ 

ใช้ ForeignKey เพื่อทำการเชื่อม Account กับ Transaction 
โดย 1 Account มีได้หลาย Transaction
```python
from django.db import models

# Create your models here.
class Account(models.Model):
    account_name = models.CharField(max_length=200)
    total = models.IntegerField(default=0)

    def __str__(self):
        return self.account_name

class Transaction(models.Model):
    account = models.ForeignKey(Account, on_delete=models.CASCADE)
    detail = models.CharField(max_length=200)
    value = models.IntegerField(default=0)
    date = models.DateTimeField('date and time')

    def __str__(self):
        return self.detail
```
install app เพื่อใช้งาน app (mysite/mysite/settings.py)
```python
INSTALLED_APPS = [
    'account.apps.AccountConfig', # เพิ่ม app
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
]
```
เมื่อมีการสร้าง Model แล้ว จะต้องบอกให้ django รับรู้และสร้าง database ขึ้นมาด้วยคำสั่งด้านล่างนี้
```python
python manage.py makemigrations account
python manage.py makemigrate
```
