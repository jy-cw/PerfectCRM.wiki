# Stark 介绍
Stark 实际就是一个CURD组件
CURD也就是增加(Create)、读取查询(Retrieve)、更新(Update)和删除(Delete)几个单词的首字母简写。也就是自定制一个具有增删改查功能的后台管理组件,类似django自带admin组件。

实现10s中完成一张表的增删改查。

# Stark 使用方法

在app目录下新建`stark.py`,文件名一定要是这个.

PS:如果要用其他名字，则需要修改下`AppConfig`的`ready`方法

## stark.py 配置

**1.导入site,ModelStark**

PS: `site`相当于admin的`admin.site` `ModelStark`相当于admin的`admin.ModelAdmin`
```
from stark.service.stark import site, ModelStark
```

**2.注册model表**
```
from stark.service.stark import site, ModelStark
from web import models

site.register(models.Server)
```
**会自动生成如下格式的增删改查url和页面**
```
/stark/[app]/[表名]/   #列表
/stark/[app]/[表名]/add #添加
/stark/[app]/[表名]/(\d+)/change  #修改
/stark/[app]/[表名]/(\d+)/delete  #删除 
```

**示例中**的server表则会自动生成如下url
```
/stark/web/server/   #列表
/stark/web/server/add #添加
/stark/web/server/(\d+)/change  #修改
/stark/web/server/(\d+)/delete  #删除 
```

model表注册之后，把相应的url 添加到权限组件中去即可和权限组件一起使用

这种注册方式，列表页面是最简单的展示页面.可以通过下面几种方法扩展

**3.自定义列表数据页 展示列**

**以下的所有自定义配置类，都需要继承ModelStark**

配置项: `list_display =[,]`

示例
```
from stark.service.stark import site,ModelStark
class Config(ModelStark):
    list_display = ["name", 'gender', 'course', "consultant",]  #写要展示的字段名称

site.register(models.User,Config)
```

也可以自定义字段函数,展示一个model中没有定义的字段

方法: `func(self, obj=None, header=None, *args, **kwargs)`

示例
```
class Config(ModelStark):
    #方法参数固定
    def display_reset_pwd(self, obj=None, header=None, *args, **kwargs):
        if header:
            return '重置密码'
        return mark_safe("<a href='#'>重置密码</a>" )
    list_display = ["name",display_reset_pwd] # list_display中直接写函数名
```
`header`返回的就是表头信息,最后的函数`return`展示的就是对应的字段内容


**4.自定义超链接字段**

配置项: `list_display_links = [,]`

```
from stark.service.stark import site,ModelStark
class Config(ModelStark):
    list_display_links = ['id']
```

**5.自定义modelform**

配置项:`modelform_class`

编辑、添加的modelform，默认都是全字段的

可以自定义这两项操作的modelform，比如只显示某些字段，给某些字段加样式等等
示例
```
from django.forms import ModelForm
from web.models import UserInfo
from django import forms
from stark.service.stark import site,ModelStark

#新加一个modelform
class UserInfoAddModelForm(ModelForm):
    confirm_password = forms.CharField(
        label='确认密码', widget=forms.PasswordInput)

    class Meta:
        model = UserInfo
        fields = [
            'name',
            'password',
            'confirm_password',]
        widgets = {
            'password': forms.PasswordInput,
        }

class Config(ModelStark):
    modelform_class = CusotmerModelForm
```

**6.批量操作**

配置项:`actions =[,]`

页面上展示批量操作按钮

示例
```
class Config(ModelStark):
    def patch_init(self, request, queryset):
        current_user_id = request.session.get("user_id")
        id_list = request.POST.getlist('selected_id')
        print(queryset)
        return HttpResponse("批量打印OK")
    patch_init.text = "批量打印"     #设置批量操作的中文名称
    actions = [patch_init]          
```
**7.根据字段过滤查询**

配置项:`list_filter = [,]`

示例
```
from stark.service.stark import site,ModelStark
class Config(ModelStark):
    list_filter = ['group',]
```


**8.根据字段模糊查询**

配置项:`search_fields = [,]`

示例
```
from stark.service.stark import site,ModelStark
class Config(ModelStark):
    search_fields = ['title','action']
```


**9.扩展url**

这种扩展url 是在/app_lable/model/ 后面加一条url

比如加一条url: /stark/web/userinfo/record/<int:id>

示例
```
from stark.service.stark import site,ModelStark
class Config(ModelStark):
    #扩展方法名一定要是这个: extra_url,会覆盖父类中的extra_url方法
    def extra_url(self):
        temp=[]
        temp.append(path('record/<int:id>/$', self.record_view))
        return temp

    def record_view(self, request, id):
        """
        查看跟进记录的视图
        """
        record_list = models.ConsultRecord.objects.filter(customer_id=id)
        return render(request, 'record_view.html', {'record_list': record_list})
```

**10.扩展url2**

这种扩展ulr，是会多出4条url

用法:`site.register(model,config,prev)`

示例
`site.register(models.UserInfo,,'my')`
会生成如下4条url
``` 
/stark/web/userinfo/my/     #列表
/stark/web/userinfo/my/add  #添加
/stark/web/userinfo/my/(\d+)/change   #修改
/stark/web/userinfo/my/(\d+)/delete   #删除
```





