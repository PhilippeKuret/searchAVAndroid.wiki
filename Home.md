You can find the code here: https://github.com/PhilippeKuret/searchAVAndroid

From the wiki:
Why was this story/feature not going to be done? 
Mobile support was not in the scope of the project

The project could really benefit from having a mobile application as it would allow users (journalist) to quickly take action on their interview footage and be the first to upload a video on social medias.

Features that could be included :

1. Uploading
2. Viewing uploaded files
3. Edit transcription
4. Burn subtitle on video

As this is a 1 credit course, I have decided to only do 2 and 3. This can allow the journalist to see and then edit the files on the go (for example while travelling) after having uploaded multiple videos.

This application was written in [Kotlin](https://kotlinlang.org/) (developed by Jetbrain and Google for Android), follows a strict MVVM architecture, is fully reactive using Rxjava (follows observer pattern, the Iterator pattern, and functional programming) and uses the latest technology that Google offers for Android ([Architecture components](https://developer.android.com/topic/libraries/architecture)).

Library used:

- [RxJava](http://reactivex.io/) (to follow observer pattern, the Iterator pattern, and functional programming)
- [Moshi](https://github.com/square/moshi)(JSON to java object converter)
- [Retrofit](https://square.github.io/retrofit/)+[OkHttp](https://square.github.io/okhttp/) (HTTP calls)
- [Timber](https://github.com/JakeWharton/timber) (for Logging)
- [Glide](https://bumptech.github.io/glide/) (for images loading)

To run the project:

1. Run the server locally with visual studio
2. Create an android emulator
3. Run the Android application

Demo video:

Philippe Kuret 27392680