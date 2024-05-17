# Adding to project
* Register app
> with Android package name: `com.example.appname`
* downloaded _`google-services.json`_ file
> save it into module (app-level) directory. (in `app` folder)
* Add Firebase SDK
>  Root-level (project-level) Gradle file (<project>/build.gradle.kts):
```
plugins {
  id("com.google.gms.google-services") version "4.4.1" apply false
}
```
>  Module (app-level) Gradle file (<project>/<app-module>/build.gradle.kts): 
```
plugins {
  id("com.android.application")
  id("com.google.gms.google-services")
  }

dependencies {
  implementation(platform("com.google.firebase:firebase-bom:33.0.0"))
}

```
***
# Code