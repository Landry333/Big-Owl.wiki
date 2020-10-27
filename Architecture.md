### Diagram:
![Architecture](https://user-images.githubusercontent.com/31963426/97352062-f7eb7200-1868-11eb-81a3-f994318b868c.png)


***

### Summary and Reason
We are creating an Android application and due to that our software project uses an Model-View-ViewModel (MVVM) architecture style [as recommended by the Android documentation itself](https://developer.android.com/jetpack/guide#recommended-app-arch). The value of this approach it that it separates the different concerns our application needs to handle into logical sections. This leads to an easier understanding of the application itself, and also makes testing much easier as different aspects of the app aren't coupled together.
***

### Description
Starting from the top, a user of this application interacts with the application through the **UI** which is made up Activities and Fragments. Activities manage the organization of the UI and pages, while Fragments represent the actual visual display, and can work with other Android components for more more complex forms of visualization (List Views, Adapters, etc.). When a user interacts with the UI, the UI then sends these interactions to a ViewModel.

A **ViewModel** represent the underlying data needed for the any part of the UI. When it has data to show, it notifies the UI that there exists data to display. The UI keeps observation of this data through what is called LiveData. This ensures that when there is a change in the data, the UI changes accordingly to display the correct information. When the UI notifies a ViewModel of an action done by the user, the ViewModel handles all the business logic necessary to complete that action using the Repository. ViewModels also hold the business logic for service related function run when someone interacts with the UI (ex: if there is a button in the UI, the logic of how that button works is in the ViewModel).

The **Repository** acts as the middleman between the **Client** (Android application) and the **Server** (Firebase). All logic regarding getting/querying for data, adding data, or updating data to be stored in the database, all using the Firebase API, exists here. The data within the database is not structured as Java objects by default (rather it is in JSON format), so the Repository ensures to map the data to a **Model** the represents data as Java objects, so that it is simple to handle in the ViewModel and UI.

We use Firebase as our Server as well as where we store our persistent data . We primarily use the **Cloud Firestore** database from Firebase to store and organize the data in a NoSQL fashion, but we also use Firebase's **User Authentication Database** to keep more sensitive user information secure (ex: passwords), as well as to handle authentication (ex: sign in, sign out) and user session logic. Another bonus of Firebase is that it automatically handles [data caching](https://firebase.google.com/docs/firestore/manage-data/enable-offline) on Android. Therefore, **Cached Data** is stored on the device so that the user can use the application, even when offline for a bit.