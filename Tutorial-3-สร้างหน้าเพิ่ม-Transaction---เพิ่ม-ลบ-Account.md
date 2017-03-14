## Tutorial 3
* add account
* delete account
* edit name
* add transaction

### Add Account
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
```python
url(r'^addaccount$', views.add_account, name='add_account'),
```
### Delete Account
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
```python
url(r'^delaccount$', views.del_account, name='del_account'),
```
### Edit Account Name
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
```python
url(r'^editname/(?P<account_id>[0-9]+)$',views.editname,name='editname'),
```
### Add Transaction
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
```python
url(r'^(?P<account_id>[0-9]+)/add_trans$',views.add_transaction,name='addtrans'),
```