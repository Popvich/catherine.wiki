1. `ls`命令

ls命令是列出目录内容(List Directory Contents)的意思。运行它就是列出文件夹里的内容，可能是文件也可能是文件夹。

`“ls -l”`命令以详情模式(long listing fashion)列出文件夹的内容。

> **`root@tecmint:~# ls -l`**
>  
> **`total 40588`**

> **`drwxrwxr-x 2 ravisaive ravisaive     4096 May  8 01:06 Android Games`**

> **`drwxr-xr-x 2 ravisaive ravisaive     4096 May 15 10:50 Desktop`**

`"ls -a"`命令会列出文件夹里的所有内容，包括以"."开头的隐藏文件。

> **`root@tecmint:~# ls -a`**
>  
> **`.gnupg          .dbus           .goutputstream-PI5VVW       .mission-control`**

> **`.adobe                  deja-dup                .grsync                 .mozilla     `**
>           
>**` .gstreamer-0.10         .mtpaint                .thumbnails             .gtk-bookmarks   `**

注意：在Linux中，文件以“.”开头的就是隐藏文件，并且每个文件，文件夹，设备或者命令都是以文件对待。`ls -l` 命令输出：

> 1. d (代表了是目录).

> 2. rwxr-xr-x 是文件或者目录对所属用户，同一组用户和其它用户的权限。

> 3. 上面例子中第一个ravisaive 代表了文件文件属于用户ravisaive

> 4. 上面例子中的第二个ravisaive代表了文件文件属于用户组ravisaive

> 5. 4096 代表了文件大小为4096字节.

> 6. May 8 01:06 代表了文件最后一次修改的日期和时间.

> 7. 最后面的就是文件/文件夹的名字

***
2.  **`lsblk命令`**

"**`lsblk`**"就是列出块设备。除了RAM外，以标准的树状输出格式，整齐地显示块设备。

> **`root@tecmint:~# lsblk`**
>  
> **`NAME   MAJ:MIN RM   SIZE RO TYPE MOUNTPOINT`**

> **`sda      8:0    0 232.9G  0 disk`**

> **`├─sda1   8:1    0  46.6G  0 part /`**

> **`├─sda2   8:2    0     1K  0 part`**

> **`├─sda5   8:5    0   190M  0 part /boot`**

> **`├─sda6   8:6    0   3.7G  0 part [SWAP]`**

> **`├─sda7   8:7    0  93.1G  0 part /data`**

> **`└─sda8   8:8    0  89.2G  0 part /personal`**

> **`sr0     11:0    1  1024M  0 rom`**

“**`lsblk -l`**”命令以列表格式显示块设备(而不是树状格式)。

> **`root@tecmint:~# lsblk -l`**
>  
> **`NAME MAJ:MIN RM   SIZE RO TYPE MOUNTPOINT`**

> **`sda    8:0    0 232.9G  0 disk`**

> **`sda1   8:1    0  46.6G  0 part /`**

> **`sda2   8:2    0     1K  0 part`**

> **`sda5   8:5    0   190M  0 part /boot`**

> **`sda6   8:6    0   3.7G  0 part [SWAP]`**

> **`sda7   8:7    0  93.1G  0 part /data`**

> **`sda8   8:8    0  89.2G  0 part /personal`**

> **`sr0   11:0    1  1024M  0 rom`**

注意：**`lsblk`**是最有用和最简单的方式来了解新插入的USB设备的名字，特别是当你在终端上处理磁盘/块设备时。