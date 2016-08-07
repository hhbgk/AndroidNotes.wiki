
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

## references
1.[Android.mk文件语法规范（Android.mk File）](http://blog.csdn.net/smfwuxiao/article/details/8530742)

2.[ NDK提供的共享库（Prebuilt）](http://blog.csdn.net/smfwuxiao/article/details/8523479)