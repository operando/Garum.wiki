ここでは、**@Pref**アノテーションについて説明します。

## name element

Preferenceのファイル名を指定します。

```java
// /data/data/<package name>/shared_prefs/sample_pref.xml
@Pref(name = "sample_pref")
public class SamplePref extends PrefModel {
...
}
```

## mode element

ファイル作成のモードを指定します。

以下のModeをサポートしています。

* [Context.MODE_PRIVATE](http://developer.android.com/reference/android/content/Context.html#MODE_PRIVATE) -> Pref.MODE.MODE_PRIVATE

以下のModeは**API Level 17から非推奨**なので、サポートしていません。

* [MODE_WORLD_READABLE](http://developer.android.com/reference/android/content/Context.html#MODE_WORLD_READABLE)
* [MODE_WORLD_WRITEABLE](http://developer.android.com/reference/android/content/Context.html#MODE_WORLD_WRITEABLE)