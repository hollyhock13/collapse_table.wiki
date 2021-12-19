# Install
## 1) windows上安装python 3.10.1
链接：
https://www.python.org/ftp/python/3.10.1/python-3.10.1-amd64.exe

## 2) pip install numpy 

## 3) pip install easycython

## 4) pip install biom-format
biom安装失败，需要安装依赖：
### a、C++ build tool
> building 'biom._filter' extension
>   error: Microsoft Visual C++ 14.0 or greater is required. Get it with "Microsoft C++ Build Tools": https://visualstudio.microsoft.com/visual-cpp-build-tools/

链接：
https://visualstudio.microsoft.com/zh-hans/thank-you-downloading-visual-studio/?sku=BuildTools&rel=16

## 4）安装成功后，运行
python collapse_table.py

>   File "E:\pcode\python3\lib\site-packages\biom\table.py", line 185, in <module>
>     from collections import defaultdict, Hashable, Iterable
> ImportError: cannot import name 'Hashable' from 'collections' (E:\pcode\python3\lib\collections\__init__.py)

> During handling of the above exception, another exception occurred:

> Traceback (most recent call last):
>   File "E:\pcode\Far\collapse_table.py", line 70, in <module>
>     if e.message != 'No module named %s'%(name):
> AttributeError: 'ImportError' object has no attribute 'message'

> 报错找不到Hashable/Iterable：

**解决方案一**
### a-fix：
XXX\python3\Lib\site-packages\biom路径下
biom中table.py中修改如下：

`# from collections import defaultdict, Hashable, Iterable`

`from collections import defaultdict`

`from collections.abc import Hashable, Iterable`

`#`

### b-fix：
XXX\python3\Lib\site-packages\biom路径下
biom中_filter.pyx修改如下：

`# from collections import Iterable` 

`from collections.abc import Hashable, Iterable` 

`#`

### c-fix：
XXX\python3\Lib\site-packages\biom路径下，执行：

`easycython.exe _filter.pyx`

***

**解决方案二**
修改python安装目录下：
xxx/Lib/collections/__init__.py   文件增加from _collections_abc import * 

> 如下：

`# For backwards compatibility, continue to make the collections ABCs`

`# available through the collections module.`

`from _collections_abc import *`

`import _collections_abc`


`***`


# Run

***


# 参考：
[https://issuehunt.io/r/wemake-services/wemake-python-styleguide/issues/2053](https://issuehunt.io/r/wemake-services/wemake-python-styleguide/issues/2053)

[https://www.anaconda.com/products/individual](https://www.anaconda.com/products/individual)

[http://www.noobyard.com/article/p-xeglcjqw-dc.html](http://www.noobyard.com/article/p-xeglcjqw-dc.html)

# Mac OS:
1. pip install bumpy 
2. pip install biom-format.
fail
3. 
[https://zhuanlan.zhihu.com/p/350656697](https://zhuanlan.zhihu.com/p/350656697)
brew reinstall gettext
brew reinstall pcre2
brew update 
brew doctor 

python3  -m pip install  --upgrade pip
(upgrade Xcode)
brew install --build-from-source gcc

4. brew install hdf5 

5. pip install h5py
HDF5_DIR=/opt/homebrew/Cellar/hdf5/1.12.1  pip install --no-binary=h5py h5py

6. pip install biom-format.

then success!