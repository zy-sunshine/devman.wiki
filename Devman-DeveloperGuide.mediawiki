= 关于权限认证 =
现在的权限认证的方式是自己维护一套 ssousers.txt ssoaccess.txt 用户账户和权限系统。

apache ssl 模块、后台网站管理系统、ssh 认证模块，都使用这个权限系统来认证。

如果趋向于标准化权限管理，个人倾向于使用 OpenLDAP，整体认证框架还是现在这种模式，只是将 ssoauth 认证替换为 OpenLDAP，而且OpenLDAP其实是有apache认证模块的。

而且OpenLDAP 也有python-ldap 模块用来维护 LDAP 权限，开发起来还是比较方便的。

= 调试技巧 =
在开发或者移植 ssoauth 的时候难免遇到问题，需要排查，在这里最好的方法呢就是 syslog 打印日志。

== apache authnz_external 模块 ==
ssodefs-c.c 中定义了一个 ssoenv_syslog 函数可以用来统一打印，格式为 ssoenv_syslog(self, LOG_ERR, fmt, arg0, arg1, ...);

或者直接用 syslog(LOG_ERR, fmt, arg0, arg1, ...);

== pam 模块 ==
在 pam 模块开发时最好用  pam_syslog 函数将日志送到 auth.log 中去。

= 测试 ssoauth 功能完整性 =
有时候部署完，想要分步测试系统的完整性，当我们只是想测试 ssousers.txt 配置中的用户是否有效可以用如下命令：
 # ./tests/ssoauth-test.exe /etc/ssoauth/ test 1 127.0.0.1 test
 env.username = [test]
 env.enchexpwd = [098F6BCD4621D373CADE4E832627B4F6]
 RESULT = 0, [success]
失败情况如下：
 # ./tests/ssoauth-test.exe /etc/ssoauth/ test 1 127.0.0.1 test1
 env.username = [test]
 env.enchexpwd = [5A105E8B9D40E1329780D62EA2265D8A]
 RESULT = 2, [service err]

= 用户与权限对应数据库 =
下面介绍了“用户”、“权限”、“绑定权限”三种情况所对应的数据库和操作。
== 添加用户 ==
在数据库中创建 DBMember，同时会在 /etc/ssoauth/ssousers.txt 同步用户信息，格式为:

<pre>
s|10059   |sunshine                        |94EFxxxxAFC1xxxxCDBDAxxxx582265E
</pre>
#s 表示该用户添加的方式是 sso 方式，如果是 l 则为本地用户
#10059 为 用户id
#sunshine 为用户名
#94EFxxxxAFC1xxxxCDBDAxxxx582265E 为密码 md5 值

== 添加权限 ==
在数据库中添加 DBPerm ，这个权限是控制用户访问后台页面的。

== 添加权限给用户 ==
新建一个权限 DBMemberPerm 描述项，其中有两个 foreign key 分别关联 DBMember 和 DBPerm，表示该用户拥有该权限，松耦合方式表示用户权限。
