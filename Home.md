### 1 Short description
This is an enhanced version of the [OpenFilesList](http://wiki.codeblocks.org/index.php?title=Open_Files_List_plugin) _codeblocks_ plugin. 

***
### 2 Presentation - features
Screenshots : [linux](http://www.mediafire.com/view/5c6hlazxfg3hn78/presentation-features-001.png), 
[win](http://www.google.com)  

The OpenFilesListPlus plugin operates like the classical OpenFilesList plugin, but in addition :
 1. you can group open files in sub-panes
 2. it has a "productivity" mode in which you switch the current edited file by **single-clicking** a file in a sub-pane

***
### 3 Manual
Click the little colored bars and see ( traffic lights have the same meaning everywhere ).  
The workspace defines panels.  
Each project defines in which panel its open files must appear in. 

***
### 4 Development status
Work in progress, no release candidate yet.  
The **'master'** branch is for the main developpement.  
The **'pub'** branch is for end-users ; versions in that branch should be runnable.

***
### 5 Install from sources

* The plugin relies on two events ( cbEVT_WORKSPACE_CLOSE_BEGIN & cbEVT_WORKSPACE_CLOSE_COMPLETE ) not
included in historical C::B source code. 
A request to merge these events was sent to the C::B team, who accepted. This has been done in 
svn revision 10502. 
In short terms, **you have to compile a _codeblocks_ svn revision >= 10502  for getting the plugin to work**.  
* wxWidgets 2.8.12 ( or 2.8.12-rc2 ) required, wxWidgets > 2.8.12 untested at the moment

#### 5.1 Install the OpenFilesListPlus sources
clone the repo : `git clone https://github.com/earlgrey-bis/cb-OpenFilesListPlus.git`  
switch to pub branch : `git checkout -b pub` 

#### 5.2 Set up C::B global vars
cb : Since you have a fresh _codeblocks_ svn revision >= 10502, define cb base field accordingly ( ex : /home/user/src/codeblocks/svn10502/trunk/src )  

wx : Windows Developpement files for wxWidgets
* Linux : you can leave blank, wx-config does the work
* Windows : ex `C:\...\wxWidgets-2.8.12-rc2-TDMgcc-x32`

#### 5.3 Build
Open the `codeblocks.oflp-plugin.workspace` within C::B

##### 5.3.1 Build : Linux
Build the devel-linux or Debug-linux target
 
##### 5.3.2 Build : Windows
Build the devel-ms or Debug-ms target

###### 5.3.3 Build : Mac
contributions welcome !

##### 5.4 Install ( all platforms )
The `OpenFilesListPlus.cbplugin` file is under the `devel` or `Debug` directory, depending the target you have compiled.
You can install the plugin from _codeblocks_ : clicking menu "plugins -> manage plugins -> install new" and select the `OpenFilesListPlus.cbPlugin` file.

***
### 6 Install from .cbplugin file
There are a few binaries availables [here](https://github.com/earlgrey-bis/cb-OpenFilesListPlus/wiki/Binaries)