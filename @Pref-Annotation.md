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
* [Context.MODE_MULTI_PROCESS](http://developer.android.com/reference/android/content/Context.html#MODE_MULTI_PROCESS) -> Pref.MODE.MODE_MULTI_PROCESS

以下のModeは**API Level 17から非推奨**なので、サポートしていません。

* [MODE_WORLD_READABLE](http://developer.android.com/reference/android/content/Context.html#MODE_WORLD_READABLE)
* [MODE_WORLD_WRITEABLE](http://developer.android.com/reference/android/content/Context.html#MODE_WORLD_WRITEABLE)

デフォルトでは、**Pref.MODE.MODE_PRIVATE**が指定されます。

Modeで[**Context.MODE_MULTI_PROCESS**](http://developer.android.com/reference/android/content/Context.html#MODE_MULTI_PROCESS)を使いたい場合は、以下のようにします。

```java
@Pref(name = "sample_pref", mode = Pref.MODE.MODE_MULTI_PROCESS)
public class SamplePref extends PrefModel {
...
}
```