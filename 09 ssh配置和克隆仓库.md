克隆远程仓库到本地仓库
## 生成ssh密钥
```bash
cd
```
先进入用户根目录
```bash
cd .ssh
```
再进入 .ssh 文件夹

在windows中的 c: \user \用户名 \ .ssh

```bash
ssh-keygen -t rsa -b 4096
```
ssh-keygen 生成密钥
-t rsa 密钥类型
-b 4096 密钥长度
![image-1782022198082.png](assets/09%20ssh配置和克隆仓库/image-1782022198082.png)
没有扩展名的是私钥，谁都不要给

公钥我们要上传到GitHub

## 如果修改过ssh密钥的名称
需要创建一个config文件
```bash
tail -5 config
Host github.com
HostName github.com
PreferredAuthentications publickey
IdentityFile ~/.ssh/私钥
```
意思是，访问GitHub时，指定使用 .ssh/私钥 密钥

## 克隆仓库
```bash
git clone ssh仓库链接
```
![image-1782023635535.png](assets/09%20ssh配置和克隆仓库/image-1782023635535.png)
可以看到，克隆成功了
把远程仓库克隆到本地了

## 上传到远程仓库
![image-1782023914265.png](assets/09%20ssh配置和克隆仓库/image-1782023914265.png)
![image-1782023926472.png](assets/09%20ssh配置和克隆仓库/image-1782023926472.png)
我们创建两个文件并提交，但是此时只是在本地仓库中
![image-1782024015499.png](assets/09%20ssh配置和克隆仓库/image-1782024015499.png)
本地仓库和远程仓库是两个独立的仓库
我们可以在本地仓库做任何修改，但是这些修改不会影响到远程仓库
反之，远程仓库也不会影响到本地仓库
要同步本地仓库和远程仓库的话，就需要 pull 和 push 命令

```bash
git push
```
![image-1782024194411.png](assets/09%20ssh配置和克隆仓库/image-1782024194411.png)
这样，远程仓库就和本地仓库同步了

第一次获得仓库：
Github -- clone -->本地

以后同步：
GitHub -- pull --> 本地
本地 -- push --> GitHub