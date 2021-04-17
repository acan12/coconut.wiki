**1. Use CoconutLostConnectionInternetDialog Dialog , if internet lost connection**
> Change message dialog by replace value
```xml
   <string name="coconut_internet_fail_message">Can\'t connect to network</string>
```
> or by passing message value
```java
   ...
   public static void show(String message, final IView iview) {
            CoconutAlertInternetNoConnectionDialog dialog =
                    new CoconutAlertInternetNoConnectionDialog(message, iview.getCurrentActivity(),
                            R.style.CoconutDialogFullScreen);
            dialog.show();
    }
```
> Just override layout `R.layout.dialog_coconut_alert_internet_noconnection`, 
  in xml layout must have : 
  * **coconut_message**
  * **coconut_btn_retry**
  * **please override @string/no_connection_message in string xml**

```xml
[[ dialog_coconut_lost_connection_internet.xml ]]

<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:gravity="center"
    android:orientation="vertical">

    <LinearLayout
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:gravity="center"
        android:paddingTop="100dp"
        android:paddingRight="50dp"
        android:paddingLeft="50dp"
        android:orientation="vertical"
        android:background="@drawable/rounded_white_bg">

        <app.beelabs.com.codebase.component.spinkit.CoconutSpinKitView
            style="@style/SpinKitView.CubeGrid"
            android:layout_width="wrap_content"
            android:layout_height="50dp"
            app:SpinKit_Color="@color/color_red"
            android:layout_centerHorizontal="true" />

        <TextView
            android:id="@+id/coconut_message"  // this id component name must have
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginTop="10dp"
            android:layout_centerHorizontal="true"
            android:text="@string/coconut_internet_fail_message"
            android:textColor="@color/color_red" />

        <Button
            android:id="@+id/coconut_btn_retry" // this id component name must have
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Reconnect Again"
            android:drawablePadding="5dp"
            android:textAllCaps="false"
            android:layout_marginTop="50dp"
            android:padding="20dp"
            android:textColor="#8c8c8c"
            android:background="@android:color/transparent" />
    </LinearLayout>

</LinearLayout>
```
```java
  <Object RxObserver>.setEnableCoconutAlertConnection(true) // true, if want to show **Lost Connection Internet Dialog**
```
as default will be linked with CoconutLostConnectionInternet
If want to direct call the popup, you just use 
```java
   CoconutAlertInternetConnection.show(getResources().getString(R.string.coconut_internet_fail_message), iview)
```

**2. Using custom font**

* Put your font assets files under `assets/fonts`
* Setup default font:
  ```java
  [App.java]
    setupDefaultFont("fonts/<YOUR_FONT_FILENAME_WITH_EXTENTION>");
  ```
    
* In styles.xml:
  ```xml
  <style name="CustomFontType" parent="android:TextAppearance">

      <!-- Custom Attribute -->
      <item name="fontPath">fonts/custom_font.ttf</item>
  </style>
  ```
        
* In TextView: 
  ```xml
  <TextView
    ...
    android:textAppearance="@style/CustomFontType"
   />
  ```

**3. Custom timeout HTTP Request**
   ```java
   // Api.java
   (ApiService) getInstance()
       .setupApi(App.getAppComponent(), ApiService.class, true,
       app.beelabs.com.codebase.IConfig.TIMEOUT_SHORT_INSECOND, 
       BuildConfig.IS_DEBUG);
   ```

**4. Color resources loading dialog layout**
> styles.xml
```xml 
    // custom style color background , update color hex in color.xml
    <color name="colorCoconut_background_dialog">#CCFFFFFF</color> 
    <color name="colorCoconut_text_dialog">#fff</color>
    <color name="colorCoconut_iconloading_dialog">#ababab</color>
    
```

**5. Use Api Loading Dialog**
> [deprecated]
```java
    showApiCustomProgressDialog(App.getAppComponent(), BasePresenter.getInstance(this, new ResourcePresenter(this)           {
        @Override
        public void call() {
            getSource();
        }
    }), "Updating...");
```

> [Recomendation]
```java
    ////// [UI]
    new ResourcePresenter(this).getSourceRX("Ambil Data", RxObserver.DialogTypeEnum.SPINKIT);

    ////// [Presenter]
    // RxObserver use specific type of view layout
    // 1. DEFAULT
    // 2. SPINKIT
    // write in Presenter layer
    new ResourceDao(this).getSourceRXDAO()
       .subscribe(new RxObserver<ProfileResponseModel>(imv, messageLoading) { ... }
       .setDialogType(RxObserver.DialogTypeEnum.SPINKIT)
```
> You can override this layout by use resource id `R.layout.dialog_coconut_spinkit_loading.xml`
```xml    
    [Layout Default]
    <?xml version="1.0" encoding="utf-8"?>
    <LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:gravity="center"
        android:orientation="vertical">
    
        <LinearLayout
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:orientation="vertical">
    
            <app.beelabs.com.codebase.component.spinkit.CoconutSpinKitView
                style="@style/SpinKitView.WanderingCubes"
                android:layout_width="wrap_content"
                android:layout_height="50dp"
                android:layout_centerHorizontal="true" />
    
            <TextView
                android:id="@+id/coconut_spinkit_message"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:layout_marginTop="10dp"
                android:layout_centerHorizontal="true"
                android:text="Loading..."
                android:textColor="@color/colorCoconut_text_dialog" />
        </LinearLayout>
    
    </LinearLayout>
```

**6. Support fragment back stack while back button pressed**
```java
    showFragment(<OBJECT_OF_FRAGMENT, 
       <RESOURCE_ID_FOR_PUT_FRAGMENT_IN_PARENT_VIEW>, 
       <IS_USE_FRAGMENT_BACKSTACK> );
```

**7. Implementation RxTimer**
```java
    RxTimer.doTimer(long delay, boolean repeat, RxTimer callback)
```

**8. Prevent from being Rooted, FakeGPS, shareApp**
```java
    SecurityUtil.isPackageInstalled(new String[]{"com.xxxx.app"}, getPackageManager());
    SecurityUtil.isRooted();
    SecurityUtil.isMockLocationEnabled(this);
```

**9. Handle alert warning for Internet lost connection snackbar**
> Activity or Fragment
```java
    // callback if internet lost connection, trigger from "Retry" action
    @Override
    public void handleRetryConnection() {
        reloadApiProcess() // action in callback
    }
```

**10. Support custom OkHTTPClient interceptor**
```java
   synchronized private static ApiService initApiDomain() {
        return (ApiService) getInstance()
                .setupApiDomain(IConfig.API_BASE_URL, App.getAppComponent(),
                        ApiService.class,
                        true,
                        app.beelabs.com.codebase.IConfig.TIMEOUT_SHORT_INSECOND, BuildConfig.IS_DEBUG,
                        new Interceptor[]{
                                new RSAInterceptor()});

    }
```
**11. Change style color for status bar**
setupStatusBarStyle(<INT Color>, <Use light or not>, <context>);