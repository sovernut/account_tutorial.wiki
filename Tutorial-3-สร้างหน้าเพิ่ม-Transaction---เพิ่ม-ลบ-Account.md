## Tutorial 3
* add account
* delete account
* edit name
* add transaction

### Add Account
เข้าไปใน index.html เพื่อเพิ่มฟอร์มสำหรับเพิ่ม Account

{% csrf_token %} มีไว้เพื่อป้องกัน [Cross Site Request Forgery](https://docs.djangoproject.com/en/1.10/ref/csrf/)

`<form action="{% url 'add_account' %}" method="post">` เมื่อกดเรียกหน้า add_account และส่งข้อมูลในฟอร์มนี้ไปด้วย

เช่น account_name
```html
<ul>
{% for a in account %}
    <li><a href="{% url 'detail' a.id  %}">{{ a }}</a></li>
{% endfor %}
</ul>
<form action="{% url 'add_account' %}" method="post">
{% csrf_token %}
<h1>Add Account</h1>
<b>Account Name
<br>
<input type="text" name="account_name"/><br>
<input type="submit" value="Add Accout" />
</form>
```
เพิ่มฟังก์ชั่น add_account ใน views.py 

`get_name = request.POST['account_name']` คือการรับค่าจาก account_name 

ใช้ try except เพื่อเวลาเจอ Error จะเข้าไปทำใน except (เช่น กำหนด error message)

`if get_name.isalpha()` เป็นการเช็คว่าเป็นตัว alphabet หรือไม่ จากนั้นก็ทำการสร้างและเซฟ account
```python
from django.urls import reverse
from django.http import HttpResponse, HttpResponseRedirect

def add_account(request):
    try:
        get_name = request.POST['account_name']
    except:
        error_msg = "Error !"
    else:
        if get_name.isalpha():
            a = Account(account_name=get_name,total=0)
            a.save()
    return HttpResponseRedirect(reverse('index'))
```
เพิ่ม url ใน urls.py
```python
url(r'^addaccount$', views.add_account, name='add_account'),
```
### Delete Account
เข้าไปใน index.html เพื่อเพิ่ม radio สำหรับลบแต่ละ Account โดยมี value คือ _ไอดีของ Account_

```html
<ul>
{% for a in account %}
    <form action="{% url 'del_account' %}" method="post"> 
    {% csrf_token %}    
    <li><input type="radio" name="account_id" value="{{ a.id }}" /><a href="{% url 'detail' a.id  %}">{{ a }}</a></li>
{% endfor %}
</ul>
<input type="submit" value="Delete Selected Accout" />
</form>
<form action="{% url 'add_account' %}" method="post">
{% csrf_token %}
<h1>Add Account</h1>
<b>Account Name
<br>
<input type="text" name="account_name"/><br>
<input type="submit" value="Add Accout" />
</form>

{{ error_msg }}
```
เพิ่มฟังก์ชั่น del_account ใน views.py เหมือน Add Account เปลี่ยนจาก save เป็น delete
```python
def del_account(request):
    error_msg = ""
    try:
        get_id = request.POST['account_id']
    except:
        error_msg = "Error! account delete."
    else:
        a = Account.objects.get(id=get_id)
        a.delete()
    return HttpResponseRedirect(reverse('index'))
```
เพิ่มใน urls.py
```python
url(r'^delaccount$', views.del_account, name='del_account'),
```
### Edit Account Name
เพิ่มใน detail.html

`{% url 'editname' account.id %}` เมื่อกด submit form แล้วจะไปเรียก urls ที่มี name='editname' แล้วส่งค่า account.id เป็น argument ด้วย
```html
<form action="{% url 'editname' account.id %}" method="post">
{% csrf_token %}
<h1>Edit Account name : </h1>
Name:
<br>
<input type="text" class="textinput" name="name"/>
<input type="submit" class="button" value="Edit" />
</form>
```
views.py เหมือนกับ Add Account ต่างตรงที่ทำการเปลี่ยนชื่อแล้วเซฟ
```python
def editname(request,account_id):
    account = get_object_or_404(Account, pk=account_id)
    try:
        get_name = request.POST['name']
    except:
        error = 1
    else:
        account.account_name = get_name
        account.save()
    return HttpResponseRedirect(reverse('detail', args=(account_id,)))
```
urls.py
```python
url(r'^editname/(?P<account_id>[0-9]+)$',views.editname,name='editname'),
```
### Add Transaction
เพิ่มใน detail.html

เมื่อกด submit ให้ฟอร์มลิงก์ไปที่ addtrans
```html
{# ------------------Add Transaction ------------------ #}
<h1>Add Transaction</h1>
<form action="{% url 'addtrans' account.id %}" method="post">
{% csrf_token %}
<br>รายละเอียด
<input type="text" class="textinput" name="detail"/>
<br>จำนวนเงิน
<input type="number" class="textinput" name="value"/><br>
ชนิด<br>
  <input type="radio" name="t_type" value="income"> รายรับ
  <input type="radio" name="t_type" value="expense"> รายจ่าย<br>
<input type="submit" class="button" value="Add transaction" />
</form>
```
เพิ่มใน views.py 

รับค่าจาก input แต่ละตัว

`if get_ttype == 'expense':` เมื่อชนิดเป็น รายจ่าย จะให้เลขติดลบ

`account.total = account.total + get_value` อัพเดทค่า total (จำนวนเงินทั้งหมด) ของ Account นั้น
```python
def add_transaction(request,account_id):
    account = get_object_or_404(Account, pk=account_id)
    try:
        get_detail = request.POST['detail']
        get_value = int(request.POST['value'])
        get_ttype = request.POST['t_type']
    except:
        pass
    else:
        if get_ttype == 'expense':
            get_value = -1*get_value
        account.total = account.total + get_value
        account.save()
        account.transaction_set.create(detail=get_detail,value=get_value,date=timezone.now())
    return HttpResponseRedirect(reverse('detail', args=(account_id,)))
```
เพิ่ม urls.py โดยมี account_id เป็น paremeter (เป็นเลข 0-9 ตั้งแต่ 1 ตัวขึ้นไป)
```python
url(r'^(?P<account_id>[0-9]+)/add_trans$',views.add_transaction,name='addtrans'),
```