# 权限介绍
程序开发时的权限控制，对于不同用户使用系统时候就应该有不同的功能，如：
* 普通员工
* 部门主管
* 总监
* 总裁

所以，只要有不同角色的人员来使用系统，那么就肯定需要权限系统。

**web程序是通过 url 的切换来查看不同的页面（功能），所以权限指的其实就是URL，对url控制就是对权限的控制**

# 权限模型

【基于角色的权限控制】

进行分配权限时只需要给指定角色分配一次权限，给众多用户再次分配指定角色即可

具体如下:
* 一个人可以有多个角色。
* 一个角色可以有多个人。
* 一个角色可以有多个权限。
* 一个权限可以分配给多个角色


用户表和角色表是多对多关系

角色表和权限表多对多关系

# 组件使用

**1.组件注册app**

settings配置
```
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'rbac.apps.RbacConfig',   #添加这一条
]
```



**2.继承rbac组件的UserInfo表**

业务表结构中的用户表需要和rbac组件中的用户有继承关系

如下
```
#业务用户表
from rbac.models import UserInfo as RbacUserInfo
class UserInfo(RbacUserInfo):
    """
    员工表,继承rbac组件中的User表,还可以另外扩展其他字段
    """
    nickname = models.CharField(verbose_name='姓名', max_length=16)
    phone = models.CharField(verbose_name='手机号', max_length=32)
    depart = models.ForeignKey(verbose_name='部门', to="Department", to_field="code",default=1,on_delete=models.CASCADE)

    def __str__(self):
        return self.nickname
```

**3.将业务系统中的用户表的路径写到settings配置文件。**
```
# 业务中的用户表,用于在rbac分配权限时，读取业务表中的用户信息。
RBAC_USER_MODLE_CLASS = "web.models.UserInfo"
# 权限字典key,此组件中不需要改动
PERMISSION_SESSION_KEY = "permission_session_key"
```

**4.配置特殊权限路径**

设置特殊路径,支持正则
```
#需要登录但是不需要权限的url
NO_PERMISSION_LIST = [
    '/$',
    '/index',
    '/user/logout'
]
#不需要登录和权限的url
VALID_URL_LIST = [
    '/user/code',
    '/user/login',
    '/admin/.*',
]
```


**5.用户权限初始化**

在用户登录逻辑中,成功登录之后进行初始化权限

用户登录逻辑示例
```
from rbac.service.init_permission import init_permission
def login(request):
    if request.method == 'GET':
        return render(request,'login.html')
    else:
        if request.POST.get('code').lower() == request.session.get('code').lower():
            user = request.POST.get('username')
            password = request.POST.get('password')
            current_user = UserInfo.objects.filter(name=user,password=password).first()
            if not current_user:
                return render(request,'login.html',{'msg':'用户名或密码错误'})
         
            init_permission(request,current_user)  #关键是这句,初始化用户权限
            return redirect('/index')
        else:
            err_msg = '验证码错误'
            return render(request, 'login.html', {'msg': err_msg})
```

**6.注册中间件进行权限校验**

settings配置
```
MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
    'django.contrib.sessions.middleware.SessionMiddleware',
    'django.middleware.common.CommonMiddleware',
    'django.middleware.csrf.CsrfViewMiddleware',
    'django.contrib.auth.middleware.AuthenticationMiddleware',
    'django.contrib.messages.middleware.MessageMiddleware',
    'django.middleware.clickjacking.XFrameOptionsMiddleware',
    'rbac.middlewares.rbac.RbacMiddleware', #新加这一条
]
```

**7.用户绑定权限**

创建对应的url权限 > 角色绑定相应权限(可以多条) > 用户绑定角色(可以绑定多条)

PS: 超级用户可以创建个url为:`/.*`的权限，这样就可以管理所有权限了.

**8.内置权限分配页**

需要手动添加权限,再给相应角色绑定才可以访问到
```
权限:分配权限
权限url:/rbac/distribute/permissions/
动作: list
所属权限组: 权限管理
关联权限: None
```

