# Detailed explanation of Windows 7 open or close Windows function interface - indexing service

## 1.What is Indexing Service [Introduction]

### Indexing Service (Indexing Service, formerly known as Indexing Server) is a Windows service that maintains file indexes. It can maintain most of the files on the computer to improve the performance of search computers and enterprise computer networks, and update the index without user intervention. In Windows 7, it was replaced by the new Windows Search indexer. In addition, there is an IFilter plug-in that can expand the indexing capability to support more file formats, and the protocol is compatible with the indexer of the old version of the index service and the new version of Windows Search.

## 2.Indexing service related history:

### Indexing Service is provided as a desktop search service in Windows NT 4.0 Option Pack [1] and Windows 2000 and later versions. [5], at that time it was used as the content search system of Microsoft server software IIS. Its origins can be traced back to Microsoft's Cairo operating system project as a content indexer for object file systems. The Cairo project was eventually abandoned, but content indexing became a component of subsequent Windows desktop and server operating systems. For example, in Windows 2000, it carries Indexing Service 3.0.

### In Windows Vista, the Content Indexing Service was replaced by the Windows Search Indexer, which is enabled by default. Indexing Service still exists in Windows Server 2008, but it is not installed and running by default. [4]

### Indexing Service was deprecated in Windows 7 and Windows Server 2008 R2. [6] and was removed in Windows 8.

## 3.search interface

### Full search is available after initial indexing. Indexing can take hours to days, depending on the size of a particular directory, hard drive speed, user activity, indexer settings, and other factors. UNC paths and mapped network drives can also be used when searching using Indexing Services, if the share server indexes the appropriate directories and is aware of being shared.

### Once Indexing Service is turned on and the appropriate indexes are built, it can be used to search in several ways: the Windows taskbar Start menu will use Indexing Service to search when it is available, even accepting complex queries. It can be used to perform queries in the "Service Query Form" of the "Computer Management" extension of the Microsoft Management Console. Also, third-party applications such as "Aim at File" and "Grokker Desktop" can use it.

### Microsoft Index Server 2.0 does not detect changes to directories on mounted partitions. It does not support mounted volumes due to technical reasons of the file system. [7]

## Related References

### 1.Introduction to Microsoft Index Server: https://learn.microsoft.com/en-us/previous-versions/office/developer/server-technologies/dd582938(v=office.11)?redirectedfrom=MSDN
### 2.Indexing Service Version 3.0: https://learn.microsoft.com/en-us/previous-versions//ms689644(v=vs.85)?redirectedfrom=MSDN
### 6.Deprecated features for Windows 7 and Windows Server 2008 R2: https://web.archive.org/web/20170826190742/https://technet.microsoft.com/en-us/library/ee681698%28WS.10%29.aspx
### 7.Information Server does not support mounted volumes (revision 1.0):https://web.archive.org/web/20121020145950/http://support.microsoft.com/kb/319506

Thanks to MDL Members: Hobby Research

provide writing

===========================================================================================

# Windows 7打开或关闭Windows功能界面详解——索引服务

## 1.什么是索引服务【简介】

### 索引服务（Indexing Service,  旧称Indexing Server）是一个维护文件索引的Windows服务，它可以维护计算机上的大部分文件以改善搜索计算机和企业计算机网络的性能，并且更新索引无需用户介入。在Windows 7中，它被新的Windows搜索索引器取代。另外，有IFilter插件可以扩展索引能力以支持更多文件格式，并且协议兼容旧版索引服务与新版Windows搜索的索引器。

## 2.索引服务相关历史：

### 索引服务是作为一个桌面搜索服务在Windows NT 4.0 Option Pack[1]和Windows 2000及之后的版本中提供。[5]，那时它作为微软服务器软件IIS的内容搜索系统。它的起源最早可追溯到微软的Cairo操作系统项目，那时它作为对象文件系统的内容索引器。Cairo项目最后被放弃，但内容索引功能成为了之后的Windows桌面和服务器操作系统的组件。例如在Windows 2000中，其搭载了索引服务3.0。

### 在Windows Vista中，内容索引服务被默认启用的Windows搜索索引器取代。索引服务在Windows Server 2008中仍然存在，但不会默认安装与运行。[4]

### 索引服务在Windows 7和Windows Server 2008 R2中就已被弃用。[6]并在Windows 8中被移除。

## 3.搜索界面

### 在初步建立索引后可进行全面的搜索。 建立索引可能花费几小时乃至几天，这取决于特定目录的大小、硬盘速度、用户活动、索引器设置和其他因素。 使用索引服务搜索时也可使用UNC路径和映射的网络驱动器，如果共享服务器索引了适当的目录并且意识到正在共享。

### 在索引服务被打开并建立适当的索引后，可以多个方面用它搜索：Windows任务栏的开始菜单在索引服务可用时会使用它搜索，甚至接受复杂的查询。 在微软管理控制台的“计算机管理”扩展的“服务查询表单”中可以用它执行查询。 以及，第三方应用程序（例如“Aim at File”和“Grokker Desktop”）可以使用它。

### Microsoft Index Server 2.0不检测处在挂载分区中的目录的变更。 由于文件系统的技术原因，它不支持挂载的卷。 [7]

## 相关参考资料

### 1.微软索引服务器简介：https://learn.microsoft.com/en-us/previous-versions/office/developer/server-technologies/dd582938(v=office.11)?redirectedfrom=MSDN
### 2.索引服务版本3.0：https://learn.microsoft.com/en-us/previous-versions//ms689644(v=vs.85)?redirectedfrom=MSDN
### 6.Windows 7和 Windows Server 2008 R2 的已弃用功能：https://web.archive.org/web/20170826190742/https://technet.microsoft.com/en-us/library/ee681698%28WS.10%29.aspx
### 7.信息服务器不支持装入的卷（修订版1.0）：https://web.archive.org/web/20121020145950/http://support.microsoft.com/kb/319506

感谢MDL会员:爱好研究

提供翻译