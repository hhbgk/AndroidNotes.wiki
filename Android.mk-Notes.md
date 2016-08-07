
## BUILD_SHARED_LIBRARY
该变量实际指向了一个Makefile，用来收集它前面所有名为 LOCAL_XXX的变量的信息，然后确定如何把指定的源码编译成目标模块。用法：include $(BUILD_SHARED_LIBRARY)     默认文件名：lib\<LOCAL_MODULE\>.so 
```bash
LOCAL_PATH := $(call my-dir) 
include $(CLEAR_VARS) 
LOCAL_MODULE    := hello-jni 
LOCAL_SRC_FILES := hello-jni.c 
include $(BUILD_SHARED_LIBRARY)
```

## BUILD_STATIC_LIBRARY
类似于BUILD_SHARED_LIBRARY，不过它用来编译静态库。静态库不会被拷贝到APK中去，它往往用来编译其他动态库。用法：include $(BUILD_STATIC_LIBRARY)    默认文件名：lib\<LOCAL_MODULE\>.a 
```bash
include $(CLEAR_VARS)
LOCAL_MODULE    := libtwolib-first
LOCAL_SRC_FILES := first.c

include $(BUILD_STATIC_LIBRARY)
```
## PREBUILT_SHARED_LIBRARY
该变量指向一个已编译好的共享库。与BUILD_SHARED_LIBRARY和BUILD_STATIC_LIBRARY不同，此时相应的LOCAL_SRC_FILES不再指定源文件(C/C++文件)，而是指向这个预编译共享库文件（例如 foo/libfoo.so）。可以在其他模块中，通过使用LOCAL_PREBUILTS变量来引用这个预编译模块。参考[Prebuilt](http://blog.csdn.net/smfwuxiao/article/details/8523479)。 
```bash
LOCAL_PATH := $(call my-dir)

include $(CLEAR_VARS)
LOCAL_MODULE := myffmpeg
LOCAL_SRC_FILES := $(MY_APP_FFMPEG_OUTPUT_PATH)/libffmpeg.so
include $(PREBUILT_SHARED_LIBRARY)
```
## PREBUILT_STATIC_LIBRARY
与PREBUILT_SHARED_LIBRARY类似，只不过这里是静态库。 参考 [Prebuilt](http://blog.csdn.net/smfwuxiao/article/details/8523479)。
```bash
LOCAL_PATH := $(call my-dir)

include $(CLEAR_VARS)
LOCAL_MODULE := dtls-prebuilt
LOCAL_SRC_FILES := $(MY_OUTPUT_PATH)/lib/libtinydtls.a

include $(PREBUILT_STATIC_LIBRARY)
````

## LOCAL_EXPORT_CFLAGS
在当前模块中，该变量记录C/C++编译器一系列选项(flags)，这些选项将会追加到使用(依赖)当前模块的其他模块(利用LOCAL_STATIC_LIBRARIES/LOCAL_SHARED_LIBRARIES)的LOCAL_CFLAGS中去。
例如，定义模块foo如下：
```bash
include $(CLEAR_VARS)
LOCAL_MODULE := foo
LOCAL_SRC_FILES := foo/foo.c
LOCAL_EXPORT_CFLAGS := -DFOO=1
include $(BUILD_STATIC_LIBRARY)
```
另一个模块bar依赖foo，定义如下：
```bash
include $(CLEAR_VARS)
LOCAL_MODULE := bar
LOCAL_SRC_FILES := bar.c
LOCAL_CFLAGS := -DBAR=2
LOCAL_STATIC_LIBRARIES := foo
include $(BUILD_SHARED_LIBRARY)
```
当编译bar.c时，编译器的flags就是'-DFOO=1 -DBAR=2'。导出的flags加上你模块本身的LOCAL_CFLAGS定义的flags就是编译器最终的flags，当然也很容易覆盖导出的flags。这种依赖关系是可传递的，例如，如果zoo依赖bar，bar依赖foo，那么zoo就会同时有bar和foo的导出flags。
注意，编译模块自身时，不会使用它所导出的flags。例如在编译上面的foo模块时， -DFOO=1 不会传递给编译器。
## LOCAL_EXPORT_C_INCLUDES
与LOCAL_EXPORT_CFLAGS类似，但是只用于头文件导出。当你的共享库有多个模块，而且互相之间有头文件依赖时有用。
## LOCAL_EXPORT_LDLIBS
与LOCAL_EXPORT_CFLAGS类似，但是只用于连接器的flag。注意这里被导人的链接器标志将追加到模块的 LOCAL_LDLIBS。
例如当foo模块是一个静态库并且代码依赖于系统库时，该变量非常有用。 LOCAL_EXPORT_LDLIBS 可以用于导出该依赖：
```bash
include $(CLEAR_VARS)
LOCAL_MODULE := foo
LOCAL_SRC_FILES := foo/foo.c
LOCAL_EXPORT_LDLIBS := -llog
include $(BUILD_STATIC_LIBRARY)

include $(CLEAR_VARS)
LOCAL_MODULE := bar
LOCAL_SRC_FILES := bar.c
LOCAL_STATIC_LIBRARIES := foo
include $(BUILD_SHARED_LIBRARY)
```
此处在编译bar模块的时候，它的链接器标志将加上一个 -llog，表示它依赖于系统提供的 liblog.so，因为它依赖 foo 模块。
## references
1.[Android.mk文件语法规范（Android.mk File）](http://blog.csdn.net/smfwuxiao/article/details/8530742)

2.[ NDK提供的共享库（Prebuilt）](http://blog.csdn.net/smfwuxiao/article/details/8523479)