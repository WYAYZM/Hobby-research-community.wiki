原文地址：[www.advancedinstaller.com/msix-introd…](https://link.juejin.cn/?target=https%3A%2F%2Fwww.advancedinstaller.com%2Fmsix-introduction.html)

原文作者：[www.advancedinstaller.com/authors/bog…](https://link.juejin.cn/?target=https%3A%2F%2Fwww.advancedinstaller.com%2Fauthors%2Fbogdan-mitrache.html)

发布时间：2018年

发现新的MSIX包格式和容器。获得5000字的快速介绍，让你快速了解Windows 10的最新打包和部署技术。订阅后可收到以下所有章节的扩展版本的未来更新。

![](https://p6-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/38704da23bb94bb39e03f419a9bacf9b~tplv-k3u1fbpfcp-zoom-in-crop-mark:4536:0:0:0.image)

## 1. 什么是MSIX？

在2018年的Windows开发者日上宣布，MSIX是一种新的通用包格式，专为Windows 10应用程序设计。桌面、移动和所有其他Windows 10设备都将得到支持。

微软将MSIX作为AppX包（最初只用于UWP应用程序）的改进版介绍给我们，通过带来他们从MSI和App-V包以及桌面桥程序中获得的知识，更好地支持Windows 10上的传统桌面应用程序。

从结构上看，MSIX包与AppX或App-V包非常相似。它基本上是一个压缩包，包含你的应用程序文件和一些配置XML文件。在这篇博文中，微软谈到了这种包格式的早期雏形，即AppX，它的祖先。

MSIX带来的主要区别是它对Win32应用程序的扩展支持，也就是我们这些年一直在使用的标准桌面应用程序。这将使你能够打包你的普通桌面应用程序，并将其发布在微软商店或简单地从你的网站上提供下载，同时利用现代Windows APIs的所有新优势。

将桌面应用程序打包成MSIX包有一些限制，这是微软为了确保新模式向我们承诺的安全性而施加的。检查上面链接的文章，确保你的应用程序适合迁移到MSIX。

## 2. MSIX容器

MSIX容器将桌面桥接应用和UWP应用的支持结合起来，如下图所示。

![](https://p6-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/e5703bd8b277414c9df855cd5281b50b~tplv-k3u1fbpfcp-zoom-in-crop-mark:4536:0:0:0.image)

### MSIX容器

    当然，以MSIX打包的经典Win32应用程序仍然只能在桌面设备上运行，因此，这些应用程序不会因为我们现在以新格式打包而 "变得 "通用。

    所有这些转换后的应用程序仍然是x86和x64位的应用程序，因此它们不能在平板电脑/手机或其他设备上运行。有一个例外，就是在S模式下运行Windows 10的Always-Connected-PC设备，其中Win32应用程序在ARM设备上运行，操作系统和特定的ARM CPU中包含仿真支持。

    就像完整的UWP应用程序一样，Win32转换后的应用程序（并打包成MSIX）可以访问UWP APIs。然而，从一个Win32应用程序，你只能访问桌面API，而从一个完整的UWP应用程序，你有可能访问不同的API（移动，Xbox，HoloLens等...），这取决于目标设备。

    这意味着，你可以使用新的Windows 10 APIs开始现代化你的Win32应用程序，甚至将整个应用程序迁移到UWP，在这种情况下，你可以得到一个完整的UWP容器的所有好处。

    在微软商店发布Win32转换的应用程序是可能的，但只针对上述的设备。

## 3. 系统资源及更多

MSIX容器将提供对Windows 10新功能的访问，如增强的安全性和对新的UWP API的访问，但同时它也会带来一些限制。

微软的建议和限制的完整列表可以在下面的文章中找到，准备打包一个应用程序（桌面桥）。

在下面，你可以找到一个MSIX包可以安装的支持的操作系统资源（Win32应用程序）的图表。当然，在此基础上，你可以迁移和扩展你的应用程序，使用新的UWP组件（应用程序服务、后台任务等......），以更好地与操作系统或其他应用程序集成。

![](https://p6-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/6a79cc66454d48879ae1917de4930fce~tplv-k3u1fbpfcp-zoom-in-crop-mark:4536:0:0:0.image)

如果你正在寻找驱动程序，MSIX包中不支持这些。微软建议所有的驱动程序都由硬件供应商上传到微软商店，这样操作系统就会自动为最终用户管理它们的安装。由于MSIX仍在开发中，我们可以期待变化，但在那之前，你仍然可以使用App-V用户采用的混合解决方案，在那里，驱动程序仍然被部署在我们的老朋友MSI包中。

## 4. 构建MSIX包

有多种工具可以帮助你建立和维护你的MSIX包。对于一个完整的工具列表，请查看微软的文档。

当然，Advanced Installer可以从头开始构建MSIX包，或者将你的旧安装程序转换为你可以维护的新项目。看看下面的视频，看看你如何轻松地从一个项目中构建MSIX和MSI包，轻松地为老的Windows 7用户和当前的Windows 10用户服务。

[www.youtube.com/watch?v=2av…](https://link.juejin.cn/?target=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3D2avv6SgcNJ4)