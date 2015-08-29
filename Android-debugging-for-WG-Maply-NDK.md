Credit goes to Nicholas Hallahan at Mapbox for the [original version](https://github.com/mapbox/mapbox-gl-native/wiki/Android-debugging-with-remote-GDB).  They put all the pieces together better, so I'm just adapting theirs for WhirlyGlobe-Maply.

# Assumptions

You're trying to debug an app built with the WhirlyGlobe-Maply Android library and it's crashing in C++...somewhere.  You've built your own app in Android Studio and the NDK support is... less than inspiring.  Here's how you debug the NDK (C++ side) without switching to Eclipse.

We're also assuming you put the WhirlyGlobe-Maply lib in `libs` as a submodule of your own project.  So `<your project>/libs/WhirlyGlobe-Maply` will get to the head of the WG-Maply tree.

# Preparation

1. Install Android Studio, SDK and NDK, including build tools and platform tools.
2. Ensure `Android/tools` and `Android/platform-tools` are on your `PATH`.  I put them in `~/Android/`.
3. Connect your device via USB
4. Check you can connect to the device by running `adb shell`. You should get the terminal from your device.
5. Exit with `exit`

# Extract system binaries from device
_(You will need to do this for every device and every Android OS version)_

1. Identify your device by name, for instance `asus_x86`
2. Create a folder to hold the Android system binaries locally e.g. `~/asus_x86`
3. `cd` into the folder
4. Create a `system_lib` and `vendor_lib` folder
5. `cd system_lib`
6. `adb pull /system/lib`
7. `cd ../vendor_lib`
8. `adb pull /vendor/lib`. If you get permissions error you will need to get a list of each file and folder in `adb shell` then copy each file one at a time with `adb pull /vendor/lib/file`
9. `cd ..`
10. `adb pull /system/bin/app_process`
11. `adb pull /system/bin/linker`

# Install GDB server

1. Go to the NDK folder.
2. Identify the `src/main/` directory of your own app.
3. Copy `gdbserver` from `android-ndk/prebuilt/android-arm/gdbserver/gdbserver` to `<your app>/src/main/jniLibs/armeabi-v7a/gdbserver.so`
4. Copy `gdbserver` from `android-ndk/prebuilt/android-x86/gdbserver/gdbserver` to `<your app>/src/main/jniLibs/x86/gdbserver.so`
5. If you need other architectures, do those too.
6. Build and run the app in Android Studio
7. Android studio will copy and install the APK with the gdbserver binaries in it to the device.

# Start the app paused

1. Open the project in Android Studio
2. Place a breakpoint in your own Fragment (or Activity) that invokes WG-Maply.  Right after the new GlobeController() or new MapController() call is perfect.
3. Start app with Run -> Debug
4. Wait for app to start and hit breakpoint
5. Run this command to get the process ID.  `adb shell ps | grep <myappname> | grep -v gdbserver | awk '{print $2}'`
6. `<yourappname>` is the name of your app.  If nothing turns up, make sure that's correct and that adb ran.

# Start gdbserver

1. Open a terminal
2. Figure out your app's full URI.  This is similar to `com.mousebird.maply.testapp`
2. Run `adb forward tcp:5039 localfilesystem:/data/data/<your app URI>/debug-pipe`
3. Run `adb shell run-as <your app URI> /data/data/<your app URI>/lib/gdbserver.so +debug-pipe --attach <app pid> &`. You'll need your app PID from the last section.
_(You will need to do this each time you restart the app as the PID will change)_
4. You should see:
`Attached; pid = <app PID>
Listening on sockaddr socket debug-socket`

# Start gdb

1. Go to the appropriate NDK folder for your device and your computer.  Let's assume an x86 Android device and a Mac computer.
1. Go to the NDK folder `android-ndk/toolchains/x86-4.9/prebuilt/darwin-x86_64/bin`
3. Run `i686-linux-android-gdb ~/<device name>/app_process`.  Remember that `<device name>` is the name of your unique device, such as `asus_x86`
4. Type `target remote :5039`
5. In GDB: `set solib-search-path ~/<device name>/:~/<device name>/system_lib:~/<device name>/vendor_lib:~/<device name>/vendor_lib/egl::<your app>/libs/WhirlyGlobe-Maply/WhirlyGlobeSrc/Android/obj/local/<arch>/`  `<arch>` is the device architecture, such as x86.
6. Check that all the debug symbols were loaded with `info sharedlibrary`
7. Check each .so has `Yes (*)` except for the last `libMaply.so` which must have only `Yes` i.e. (no star). If not double check your `solib-search-path`
8. Now you'll stop in any crashes on the NDK side.  If you want to set a breakpoint to test, try `break Java_com_mousebird_maply_MaplyRenderer_initialise`
9. Type `c` to give Android Studio control back.  You should be able to move back and forth between the two debuggers.

