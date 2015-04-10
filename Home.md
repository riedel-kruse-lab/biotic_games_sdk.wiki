Welcome to the biotic_games_sdk wiki!

Troubleshooting: for my installation (Windows 8.1), I had to do the following...  
1) In local.properties, include path to NDK   
ndk.dir=C\:\\Users\\honestykim\\.AndroidStudioBeta\\android-ndk-r10c  
2) In the folder that contains the OpenCVLibrary-2.4.9.cpp I created a dummy file named empty.c  
https://code.google.com/p/android/issues/detail?id=66937  
3) In the OpenCV build.gradle I added the following lines:  
sourceSets.main {  
        jni.srcDirs = []  
        jniLibs.srcDir 'src/main/libs'  
    }  
http://stackoverflow.com/questions/21096819/jni-and-gradle-in-android-studio

Overall, I'm very confused and not sure why it wasn't working/is working now.

-Honesty