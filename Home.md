### 1 Short description
This is an enhanced version of the [OpenFilesList](http://wiki.codeblocks.org/index.php?title=Open_Files_List_plugin) _codeblocks_ plugin. 

### 2 Presentation - features
Screenshots [here](http://www.mediafire.com/view/5c6hlazxfg3hn78/presentation-features-001.png), 
[here](http://www.mediafire.com/view/32twxxgs23kx29f/presentation-features-002.png)  

The OpenFilesListPlus plugin operates like the classical OpenFilesList plugin, but in addition :
 1. you can group open files in sub-panes
 2. it has a "productivity" mode in which you switch the current edited file by **single-clicking** a file in a sub-pane

### 3 Manual
Click the little colored bars and see ( traffic lights have the same meaning everywhere ).  
Panels are workspace-dependant.  
Each project defines in which panel its open files must appear in. 

### 4 Development status
Work in progress, no release candidate yet. The **'alpha'** tagged commits should be runnable, I use them.

### 5 Getting it working ( Linux only for the moment )

#### 5.0 Prerequisites

The plugin relies on two events ( cbEVT_WORKSPACE_CLOSE_BEGIN & cbEVT_WORKSPACE_CLOSE_COMPLETE ) not
included in the original C::B source code. 
A request to merge these events was sent to the C::B team, who accepted. This has been done in 
svn revision 10502. 

In short terms, **you have to compile a _codeblocks_ svn revision >= 10502  for getting the plugin to work**.  

#### 5.1 _codeblocks_ installation

##### 5.1.1 Getting the sources
Easy, checkout a svn revision ( >= 10502 ) from their [their svn repository](http://svn.code.sf.net/p/codeblocks/code/trunk), for example if you want to get the revision 10502 :  
`svn checkout svn://svn.code.sf.net/p/codeblocks/code/trunk@10502`

##### 5.1.2 Build & install

###### 5.1.2.1 Linux
If you dont already have a _codeblocks_ version on your system, you can just issue  
`$./bootstrap && ./configure && make`  
then  
`#make install`  

If you already have a _codeblocks_ version on your system, else you remove the installed one with your package manager and do like above, else you install a second one. Here follows how to do that.

* 1 create a directory for installation, for example "/usr/local/codeblocks"  
`#mkdir /usr/local/codeblocks`  
`#ln -s /usr/local/codeblocks /usr/local/codeblocks/share` ( no error here, type that )  

* 2 from the _codeblocks_ source tree :  
`$./bootstrap`  
`$./configure --prefix="/usr/local/codeblocks" --exec-prefix="/usr/local/codeblocks" --datarootdir="/usr/local/codeblocks" --datadir="/usr/local/codeblocks"`  
`$make`  
`#make install`  

* 3 for running it do :  
`$export LD_LIBRARY_PATH="/usr/local/codeblocks"`  
`$/usr/local/codeblocks/bin/codeblocks`  
You can automate these commands in a bash script for commodity :
```
#!/bin/bash
export LD_LIBRARY_PATH="/usr/local/codeblocks"
exec /usr/local/codeblocks/bin/codeblocks
```

###### 5.1.2.2 Mac
?
###### 5.1.2.3 Windows
?
#### 5.2 _OpenFilesListPlus_ installation

##### 5.2.1 Getting the sources
Get the latest 'alpha' tagged commit on github.

##### 5.2.2 Build ( all platforms )

* Open `codeblocks.oflp-plugin.workspace` within _codeblocks_.  
* Set the include path for the _codeblocks_ source tree you have downloaded [like this](http://www.mediafire.com/view/zd7q3v80igooyq2/compile-specify-cb-sdk-path.png).  
* Select target 'public' and compile.  

This should give you 3 files : `libOpenFilesList.so` , `OpenFilesListPlus.zip` `OpenFilesListPlus.cbPlugin`.

##### 5.2.3 Install ( all platforms )

You can just install the plugin from _codeblocks_ ( the one that you just have compiled ), clicking menu "plugins -> manage plugins -> install new" and select the `OpenFilesListPlus.cbPlugin` file.

#### 6 issues
Compiling against wxWidgets >= 3.0 is not yet tested.