#### 1 Short description
This is an enhanced version of the [OpenFilesList](http://wiki.codeblocks.org/index.php?title=Open_Files_List_plugin) _codeblocks_ plugin.

#### 2 Presentation - features
Screenshots [here](https://github.com/earlgrey-bis/cb-OpenFilesListPlus/wiki/screenshots)

The OpenFilesListPlus plugin operates like the classical OpenFilesList plugin, but in addition :
 1. you can group open files in sub-panes
 2. it has a "productivity" mode in which you switch the current edited file by **single-clicking** a file in a sub-pane

#### 3 Manual
Click the little colored bars and see ( traffic lights have the same meaning everywhere ).  
Panels are workspace-dependant.  
Each project defines in which panel its open files must appear in. 

#### 4 Development status
Work in progress, no release candidate yet. The **'alpha'** tagged commits should be runnable, I use them.

#### 5 Getting it ( Linux only for the moment )
  Get the last **'alpha'** tagged version from github.

##### 5.1 Compilation
  Can be compiled from _codeblocks_ ( Open the "cb-oflp-plugin.workspace" file ).

##### 5.1.1 Prerequisites
  For compiling, 

  - you **must** have the _codeblocks_ sources installed.  
    The path to the _codeblocks_ sdk you want to compile against **must** be specified in the _codeblocks_ 
    "build options" --> "search directories" [dialog](http://www.mediafire.com/view/i4hnc65gjtyrcw2/compile-
    specify-cb-sdk-path.png)

  - the plugin relies on two events ( cbEVT_WORKSPACE_CLOSE_BEGIN & cbEVT_WORKSPACE_CLOSE_COMPLETE ) not
    included in the original C::B source code. **It means that you have to recompile _codeblocks_**.  
    A request to merge these events has been set to the
    C::B team, who has accepted. Wait & see.
    Meanwhile I made a [patch](http://github.com/earlgrey-bis/cb-OpenFilesListPlus/blob/master/src/svn10499.cbEVT_WORKSPACE_CLOSE.patch) for C::B svn10499 :  
    `cd svn10499/trunk`  
    `patch -R -p2 < svn10499.cbEVT_WORKSPACE_CLOSE.patch`

##### 5.2 Installation
  Once you have 

  - compiled & installed _codeblocks_ patched with the cbEVT_WORKSPACE_CLOSE events
  - compiled OpenFilesListPlus

copy the OpenFilesListPlus.zip and the libOpenFilesList.so files in the _codeblocks_ installation folders. The plugin should load automatically at _codeblocks_ startup.



#### 6 issues
Compiling against wx-3.0 is not yet tested.