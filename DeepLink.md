In Android, a deep link is a link that takes you directly to a specific destination within an app.

### Implicit deep link
An [implicit deep link](https://developer.android.com/training/app-links/deep-linking) refers to a specific destination in an app. When the deep link is invoked—for example, when a user clicks a link—Android can then open your app to the corresponding destination.

Deep links can be matched by URI, intent actions, and MIME types. You can specify multiple match types for a single deep link, but note that URI argument matching is prioritized first, followed by action, and then MIME type.

Here's an example deep link that contains a URI, an action, and a MIME type:
```kotlin
<fragment android:id="@+id/a"
          android:name="com.example.myapplication.FragmentA"
          tools:layout="@layout/a">
        <deeplink app:uri="www.example.com"
                app:action="android.intent.action.MY_ACTION"
                app:mimeType="type/subtype"/>
</fragment>
```

### Explicit deep link
An [explicit deep link](https://developer.android.com/training/app-links/deep-linking) is a single instance of a deep link that uses a [PendingIntent](https://developer.android.com/reference/android/app/PendingIntent) to take users to a specific location within your app. You might surface an explicit deep link as part of a notification or an app widget, for example.
```kotlin
val pendingIntent = NavDeepLinkBuilder(context)
    .setGraph(R.navigation.nav_graph)
    .setDestination(R.id.android)
    .setArguments(args)
    .createPendingIntent()
```
