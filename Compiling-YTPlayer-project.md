Since there is the involvement of IAP and some API_KEYS the project will not compile in Android Studio because of some missing class files and variables.

So here I will show you to create some dummy classes and variables to compile the project.

* First-off clone the repo using [git](https://git-scm.com/downloads) and open the project in [Android Studio](https://developer.android.com/studio/install).

```
git clone https://github.com/KaustubhPatange/YTPlayer.git
```
_Remember not to upgrade any gradle dependencies and plugins, keep it as it is._

* Now create a new java interface class in com > kpstv > youtube > AppInterface.java and add this code.

```java
public interface AppInterface {
    String[] API_KEYS = new String[] {"YOUTUBE_DATA_API_KEY_1","YOUTUBE_DATA_API_KEY_1"};
    String SOUNDCLOUD_API = "KEY";
    String razorpayKEYID="KEY";
    String razorpayKEYSECRET="KEY";
}
```

* Now edit a method in com > kpstv > youtube > utils > YTUtils.java file named **openPurchaseActivity** and put comment to it's method like shown.

```java
 public static void openPurchaseActivity(Context context) {
        /*Intent intent = new Intent(context, PurchaseActivity.class);
        context.startActivity(intent);*/
    }
```

* Edit file com > kpstv > youtube > SplashActivity.java and put a comment to this two lines of code as shown.

```java
/* if (pref.getBoolean("pref_purchase",false))
            BillingUtils.publishPremium(); */
```

* Finally delete the java file com > kpstv > youtube > PurchaseActivity.java.
* Compile the project and it should work :)

_So what we did is we added a dummy interface class which contains all important API keys (which you've to manually replace by creating a new one from official websites and replacing it in code) and removed option of buying premium content._