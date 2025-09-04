## Review 
  * Nullable types
    ```Kotlin
    fun sendMessageToClient(
           client: Client?, message: String?, mailer: Mailer
    ) {
      if (client == null) {
         return
      } 
      if (message == null) {
         return
      }
      if (client.personalInfo == null) {
         return
      }
      if (client.personalInfo.email == null) {
         return
      }
      mailer.sendMessage(client.personalInfo.email, message) 
    }
    ```
  * Nothing type
    * TODO() can serve the same purpose as returning Nothing 
    * What does "Exception" mean in the programming language?
      * The errors that cannot be handled in run-time!
      * [Example of handling an exception](https://play.kotlinlang.org/#eyJ2ZXJzaW9uIjoiMi4yLjEwIiwicGxhdGZvcm0iOiJqYXZhIiwiYXJncyI6IiIsIm5vbmVNYXJrZXJzIjp0cnVlLCJ0aGVtZSI6ImlkZWEiLCJjb2RlIjoiZnVuIG1haW4oKSB7XG4gICAgdHJ5IHtcblx0XHRwcmludGxuKGRpdmlkZXIoMiwgMCkpICAgICAgICBcbiAgICB9IGNhdGNoIChlOiBJbGxlZ2FsQXJndW1lbnRFeGNlcHRpb24pIHtcbiAgICAgICAgcHJpbnRsbihcIk9vcHMhICRlXCIpXG4gICAgfSBcbn1cblxuZnVuIGRpdmlkZXIobnVtZXJhdG9yIDogSW50LCBkZW5vbWluYXRvciA6IEludCk6IERvdWJsZSB7XG5cdGlmIChkZW5vbWluYXRvciA9PSAwKSB7XG4gICAgICAgIHRocm93IElsbGVnYWxBcmd1bWVudEV4Y2VwdGlvbihcIkRlbm9taW5hdG9yIGNhbm5vdCBiZSB6ZXJvXCIpXG4gICAgfVx0XG4gICAgcmV0dXJuIG51bWVyYXRvci50b0RvdWJsZSgpIC8gZGVub21pbmF0b3Jcbn0ifQ==)
  * Lambdas
    * What is functional programming (compared with Object-oriented programming)? 
    * Lambda can well support Immutablility
    * Lambdas can work the same as Objects/Variables

## Next Steps
  * Koans - [Data classes](https://play.kotlinlang.org/koans/Classes/Data%20classes/Task.kt)
  * Install Android Studio - https://developer.android.com/studio
  * Run the codelab of creating your first Android app - https://developer.android.com/codelabs/basic-android-kotlin-compose-first-app#0