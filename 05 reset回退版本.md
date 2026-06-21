![image-1781948218131.png](assets/05%20reset回退版本/image-1781948218131.png)
mixed 是默认参数

## soft

```bash
git reset --soft 版本id
```

![image-1781949102935.png](assets/05%20reset回退版本/image-1781949102935.png)
可以看到我们当前提交了两次

![image-1781949298549.png](assets/05%20reset回退版本/image-1781949298549.png)
工作区有3个文件

![image-1781949352657.png](assets/05%20reset回退版本/image-1781949352657.png)
file3的内容也在
暂存区中

显示所有在暂存区的内容（已经提交过的也在）
```bash
git ls-files
```
看图1的状态
提示我们 file3是一个新文件，这是因为soft回退时，工作区和暂存区都不会删除，所以file3是存在的
但是我们回退到了第二个版本，file3是在第三个版本才添加的，所以对于第二个版本来说，file3是新文件

为什么是已跟踪的状态呢，
	我的理解是，第三个版本是添加了file3，我们回退到了第二个版本；又不清理暂存区，所以对于第二个版本，file3是新文件，但没有清理暂存区，所以就为已跟踪状态

## hard

```bash
git reset --hard 版本id
```

相对回退
```bash
git reset --hard HEAD^
```
HEAD是一个指针，指向当前分支的最新一次提交
`^` 或 `~` 上一个版本
`~ + 数字` 回退好几步

![image-1781950901992.png](assets/05%20reset回退版本/image-1781950901992.png)
只有两次提交了

![image-1781951414730.png](assets/05%20reset回退版本/image-1781951414730.png)
工作区只有两个文件了

![image-1781951463384.png](assets/05%20reset回退版本/image-1781951463384.png)
暂存区也只有两个文件了

## mixed(默认)

```bash
git reset HEAD^
```

![image-1781951667296.png](assets/05%20reset回退版本/image-1781951667296.png)
只有两个提交

![image-1781951751669.png](assets/05%20reset回退版本/image-1781951751669.png)
工作区有3个文件

![image-1781951782162.png](assets/05%20reset回退版本/image-1781951782162.png)
暂存区两个文件

![image-1781951812623.png](assets/05%20reset回退版本/image-1781951812623.png)
没有被跟踪

## 误删除
误删除也不用担心
可以查看操作的历史记录
```bash
git reflog
```
![image-1781951985392.png](assets/05%20reset回退版本/image-1781951985392.png)

找到误删除之前的版本id，
然后回退就行了