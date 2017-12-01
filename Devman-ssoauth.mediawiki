= ssoauth 设计 =

== ssoauth 需求 ==

* ssoauth 需运行于服务器，该服务器应具有SSO帐号认证接口访问权限；
* ssoauth 可以接受客户端授权请求，以实现通过办公帐号 ssh 授权；
* 可根据服务不同，配置哪个用户能享受哪个服务；
* 可以通过 ssoauth 配置的服务包括： ssh 登录、git访问、svn访问、https访问；

== ssoauth 实现 ==

* 为支持 ssh 登录、git访问，ssoauth 需支持 pam 验证方式；
* 可直接通过 apache mod_authnz_external 实现 https/svn 访问，也可尝试通过 apache mod_authn_pam 实现；我们使用的是前者直接实现，优点是可以与系统账户分开管理用户账户。
* 在 /etc/ssoauth/ssousers.txt 中保存本机可能的所有用户名、口名密文对。该文件的访问权限与 /etc/shadow 相同；
* 在 /etc/ssoauth/ssoaccess.txt 中决定是否允许某用户访问指定服务；
* 实现 libnss_ssoauth.so，分别提供 auth/account/password 相关的各项服务。从而通过 pam 实现与 ssoauth 的对接。可能的服务如下：
:* auth 服务：
::* local-check：检查所提供的用户名、口令，是否出现在 /etc/ssoauth/ssousers.txt 之中；
::* remote-check：检查所提供的用户名、口令，远程认证方是否认可；
:* account 服务：
::* local-check：检查所提供的IP、用户名、具体服务相关信息(例如svn项目名)，是否符合 /etc/ssoauth/*.txt 中的要求；
::* remote-check：检查所提供的IP、用户名、具体服务相关信息(例如svn项目名)，远程认证方是否认可；
:* password 服务：
::* addpasswd：向 /etc/ssoauth/ssousers.txt 中添加条目；
::* delpasswd：从 /etc/ssoauth/ssousers.txt 中删除条目；
* 利用pam、libnss_ssoauth.so和其他pam模块，实现：
:* apache、svn 认证；
:* 一个监听服务，实现：
::* 从 /etc/ssoauth/ssousers.txt 中删除条目；
::* 转发删除条目信息；
::* 管理 /etc/ssoauth/*.txt 的内容；
:* ssh、git 认证。
* 关于 git 认证，可能需要统一的 git 登录帐号。登录后提交ssh证书，根据ssh证书区分用户(pam module实现)。识别用户后要求客户端输入该用户的口令以完成认证。
:* 是否能够区分 git 的 ssh 登录和普通的 ssh 登录？若能够区分，则可以禁用 ssh 登录。具体实现中已经区分。
