モデルの作成は、以下のことが重要です。

* クラスは**PrefModel**を継承する
* クラスに**@Pref**アノテーションを指定する
* SharedPreferencesに保存するフィールドには、**@PrefKey**aアノテーションを指定する

下の例では、フィールドのクセス修飾子がpublicですが、privateなどでも大丈夫です。

```java
@Pref(name = "app_status")
public class AppStatus extends PrefModel {

    @PrefKey
    public String appName;

    @PrefKey
    public int startupCount;

    @PrefKey
    public boolean showNotification;
}
```