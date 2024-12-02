<div align="center">
  <img src="https://github.com/user-attachments/assets/a86f06de-727b-4a93-83be-21ee35cbeee3" width="400" />
</div>


In this sprint,you will continue building functionalities and BQs inyourapp and dashboard.   Moreover,   you   are   going   to   includemulti-threading/asynchronous strategies for threading/concurrencyand micro-optimization strategie

# Value  Proposition


# Features

## Sprint 2

This are the implemented features for both apps:

### Campus Recycling Map:

* An interactive map that highlights the locations of recycling bins and other waste disposal points across the campus.
* Users can find the nearest recycling bin, promoting convenience and accessibility.

### App authentication

* An interactive GUI that allows the user to log in and log out of the app using Auth0. 

### Verification through Camera:

* Image recognition feature that uses the phone’s camera to verify that users are properly recycling.
* Users must scan their recycling actions, and points are only awarded after successful verification, ensuring accountability.

## Sprint 3

This are the implemented features for both apps:

### Campus Recycling Map:

* An interactive map that highlights the locations of recycling bins and other waste disposal points across the campus.
* Users can find the nearest recycling bin, promoting convenience and accessibility.

### App authentication

* An interactive GUI that allows the user to log in and log out of the app using Auth0. 

### Verification through Camera:

* Image recognition feature that uses the phone’s camera to verify that users are properly recycling.
* Users must scan their recycling actions, and points are only awarded after successful verification, ensuring accountability.

### Notifications:

* Daily Reminder to Recycle: This notification can be scheduled to go off every day at a specific time.
* End of Day Streak Reminder: This notification can be scheduled towards the end of the day to remind users to recycle and keep their streak.

### Recycle view:

The Recycle View feature allows users to view recycling information, displaying the latest information when online and local data when offline, ensuring uninterrupted access. 


## Sprint 4 

### Scoreboard: Ranking of Users by Points

A feature that displays a leaderboard of users ranked by their recycling points.

* Multi-threading/Concurrency: Fetch and sort the list of users by points using a multi-threaded approach to ensure smooth performance and faster data processing.
* Caching: Only the top 25 users are displayed, with the data being cached locally to improve load times and reduce redundant calls to Firebase.
* Eventual Connectivity (EC): The scoreboard updates automatically when the app detects internet connectivity, ensuring the latest scores are reflected.
* View: Scoreboard

### Point Allocation for Recycled Objects

Users earn points for recycling items, which are reported to Firebase for tracking and leaderboard updates.

* Eventual Connectivity (EC): Points are awarded and logged in Firebase only when an image of the recycled object is scanned while the device is connected to the internet. If offline, the system queues the action for future submission.
* Multi-threading/Concurrency: Scanning and uploading the image use concurrent threads to avoid blocking the main UI thread.
* View: Profile

### Streak Tracking: Calendar of Recycling Activity

A calendar view displays the days a user has recycled, helping users track their streaks and stay motivated.

* Local Storage: Recycling activity data is saved locally to ensure offline access and smooth loading.
* Eventual Connectivity (EC): If there’s no internet, the calendar shows locally stored data. Once connected, the app synchronizes data with the server to ensure consistency.
* View: Calendar


# Business  questions  (BQ)

## Sprint 2

### Type 1 - App Telemetry (Performance):
- How many users access the app by platform (Swift or Flutter) per hour of the day?
This is a type 1 question because it analyzes the peaks of app usage by platform and hour, helping to manage service availability and resource allocation.

### Type 2 - User Experience Improvement:
- What is the time the app takes to scan an object and show the recommendation?
This is a type 2 question because it directly improves the user experience by measuring and optimizing the efficiency of the scanning process in the app.

### Type 3 - Feature Analysis (Functionality):
- How many times do the users consult the recycle map section to locate the recycling points?
This is a type 3 question because the feature might be upgraded to be more appealing or useful for the user.

### Type 4 - Data-Derived Insights:
- What is the most visited location to recycle on campus?
This is a type 4 question because it focuses on identifying the strategic recycling locations on campus that students use the most. This information can help improve these locations.

- Which platform (iOS or Android) has been the most used overtime? 
This is is a type 4 question because it uses platform usage data (iOS vs Android) to inform strategic decisions about future resource allocation. By analyzing historical trends, the business can optimize development efforts, feature improvements, and support for the most-used platform, leading to more efficient resource utilization and potentially maximizing profit.

- What are the most frequently recycled objects?
This is a type 4 question because it focuses on understanding recycling patterns, which can help improve the placement of recycling bins and design educational initiatives based on recycling habits.

## Sprint 3

### Type 2:

- **What are the closest recycling points?:** It’s type 2 because the user is going to interact with the map displayed on the app.

- **How effective is the ‘Daily Reminder to Recycle’ notification in encouraging users to login within the same day?**: This is a type 2 question because it measures user interaction with the daily notification by tracking how many users log a recycling activity after receiving it. The data helps optimize notification timing to maximize engagement,  and the notifications are shown to the user.

### Type 3:

- **How frequently do users return to the app within 24 hours of their last login?:** This is a type 3 question because it focuses on understanding user engagement with the app's core functionality. By analyzing this return frequency, the business can gauge the app's ability to retain users and make data-driven decisions on features or improvements that may increase user retention and re-engagement.

- **What percentage of users access the map through the navbar vs. the main page button?:** This is a type 3 question because it focuses on understanding user engagement with the app's flow. By analyzing this return frequency (fraction), the business can measure the most accessible way of entering this feature and consider changes on the user interface given the proportions of usage.

- **How frequently do users choose to classify their garbage through the scan feature versus consulting the recycle information section?:** This is a Type 3 question because it helps analyze user preferences and engagement with the app's core functionalities. By understanding the proportion of users who prefer the scan feature over the recycle information section, the app team can assess the value of each feature and explore potential enhancements based on user behavior.


### Type 5:

- **What recycling information should we add or update based on user engagement data to different trash types to make the information more effective?**: This is a Type 5 question, combining Type 3 (New or updated features) and Type 4 (Benefits from data). It focuses on analyzing user engagement data to identify which recycling information tips is the most effective and which need improvement, guiding updates or additions to enhance the feature's educational impact.


## Sprint 4 

# Flutter

## Micro-optimization Strategies

### Before Profiling 

### After profiling


## Eventual connectivity strategy(ies)

### Profile view

The connectivity handling in the Profile View is designed to achieve the following:

* **Real-Time Monitoring:** Detect changes in internet connectivity as they happen.
* **Safe Actions:** Prevent critical actions like saving profile updates or logging out if no internet connection is available.
* **User Feedback:** Display clear messages to inform users when connectivity issues occur.


![Pup up notification](https://github.com/user-attachments/assets/f23bfa4d-ccc7-4049-87f6-ecbf936f8194)

![Profile View ECNs](https://github.com/user-attachments/assets/e757f882-60bb-458b-9ced-7e23484c0bdb)


When the profile screen initializes, the app checks the current internet connection state using the Connectivity instance. This initial state is stored in a boolean variable, _isConnected, to determine whether the device is online. Additionally, a listener is set up to continuously monitor connectivity changes while the view is active.

The _updateConnectionStatus method is called whenever the connectivity state changes. It updates the _isConnected variable and ensures that the UI reflects the current connection status. For instance, buttons for saving the profile or logging out are disabled if the device is offline.

When users attempt to perform actions like saving their profile or logging out without an active connection, the app displays a SnackBar message notifying them of the issue. This ensures a smooth user experience by clearly explaining why the action cannot be completed.


## Local storage strategy(ies)

## Multi-threading strategy(ies)

In Flutter, the main thread, also called the UI thread, is responsible for rendering the interface and handling user interactions. Long-running or blocking tasks on this thread can cause the app to freeze or become unresponsive. To avoid such issues, Flutter relies on the Dart async and await keywords, along with isolates (Dart's threading model), to perform asynchronous operations in the background without blocking the UI.

In other words, multithreading is implicitly achieved using Dart's Future, async, and await constructs. These enable the execution of asynchronous tasks, such as camera initialization, capturing photos, and updating Firestore, without blocking the UI thread. Here's how multithreading is utilized in the app: 

```dart
Future<void> _addPointsToFirestore(int newPoints) async {
  final userDoc = FirebaseFirestore.instance.collection('users').doc(userEmail);

  final docSnapshot = await userDoc.get(); // Async read from Firestore

  if (docSnapshot.exists) {
    final data = docSnapshot.data() as Map<String, dynamic>;
    final history = List<Map<String, dynamic>>.from(data['points']['history'] ?? []);
    final totalPoints = data['points']['total'] ?? 0;

    // Updating Firestore
    await userDoc.update({
      'points.history': history,
      'points.total': totalPoints + newPoints,
    });
  } else {
    // Creating a new Firestore document
    await userDoc.set({
      'points': {
        'history': [
          {'date': DateTime.now().toIso8601String().split('T')[0], 'points': newPoints},
        ],
        'total': newPoints,
      },
    });
  }
}
```

* Firestore read (get) and write (update, set) operations are inherently asynchronous due to the network latency involved.
* These operations are performed in the background using async and await, ensuring the UI remains responsive even during database updates.

```dart
Future<void> _checkInternetConnection() async {
  var connectivityResult = await Connectivity().checkConnectivity();
  setState(() {
    _isConnected = connectivityResult == ConnectivityResult.mobile ||
        connectivityResult == ConnectivityResult.wifi;
  });
}
```

* Checking the internet connection involves querying the device's current network state, which can be slow.
* By making this call asynchronous with await, the app doesn't block the main thread while waiting for the result.
* The connectivity state is updated in the background, and the UI is refreshed with setState once the result is available.

Multiple operations, such as checking connectivity, initializing the camera, and updating Firestore, can occur simultaneously without interfering with each other.

## Caching strategy(ies)

