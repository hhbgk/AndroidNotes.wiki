1.在主线程调用JNI方法时，不允许调用AttachCurrentThread/DetachCurrentThread方法分离或连接JVM(主要是DetachCurrentThread时崩溃)，在子线程才可以使用。

2.在JNI回调Java方法时，静态和非静态方法的区别：    
`NativeType CallStatic<type>Method(JNIEnv *env, jclass clazz, jmethodID methodID, ...);`    
`NativeType Call<type>Method(JNIEnv *env, jobject obj, jmethodID methodID, ...);`    
ref：[Java Native Interface (JNI)](https://www3.ntu.edu.sg/home/ehchua/programming/java/JavaNativeInterface.html)