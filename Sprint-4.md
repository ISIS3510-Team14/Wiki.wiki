<div align="center">
  <img src="https://github.com/user-attachments/assets/a86f06de-727b-4a93-83be-21ee35cbeee3" width="400" />
</div>


In this sprint,you will continue building functionalities and BQs inyourapp and dashboard.   Moreover,   you   are   going   to   includemulti-threading/asynchronous strategies for threading/concurrencyand micro-optimization strategie

# Value  Proposition
Empowering Sustainable Habits through Gamification and Accessibility

The app’s value proposition is centered on gamifying recycling to build sustainable habits while making recycling accessible, engaging, and educational. By leveraging features like user streaks, point allocation, leaderboards, and the campus recycling map, the app creates a community-driven experience that motivates users to recycle consistently.

### **Justification for the Value Proposition**

The app's **value proposition** is rooted in its ability to **gamify recycling**, making the process not only habitual but also rewarding and accessible. This justification combines the features, business questions, revenue model, and collected data to show how the app delivers value to users, the university, and sustainability initiatives.

#### **Features Driving User Engagement and Habit Formation**
The app leverages a **streak tracking system**, **point allocation for recycling**, and a **leaderboard** to build a strong motivation loop for users. These features encourage daily recycling while creating a sense of achievement through visible progress and friendly competition. The **campus recycling map** adds accessibility by addressing a common barrier—locating recycling bins—while the **camera verification** feature ensures that recycling actions are legitimate, enhancing the trustworthiness of the leaderboard.

#### **Business Questions Guiding Optimization**
By addressing questions like *"How effective are streak reminders?"* and *"What are the most recycled objects?"*, the app continuously evaluates its ability to engage users and educate them on sustainable practices. For example, insights from *"How frequently do users return within 24 hours of their last login?"* help improve retention strategies, ensuring that the app remains an integral part of the user's daily routine.

#### **Revenue Model Supporting Sustainability**
The app’s **university sponsorship model** aligns with institutional green initiatives, where the university funds the app to improve campus-wide recycling rates. Additionally, by providing **data insights**—such as the most visited recycling points or peak recycling times—the app justifies its value as a tool for optimizing campus waste management systems.

#### **Data as the Foundation of Impact**
The app collects and utilizes data to inform both its features and its broader impact:
- **Recycling habits** are tracked through streaks and activity calendars, providing users with visual motivation while delivering actionable insights to campus planners.
- **Leaderboard metrics** foster community engagement and highlight exemplary recyclers, while also enabling friendly competition.
- **User preferences** captured through map interactions and camera scans help refine the app's usability, ensuring it meets user needs.

#### **Seamless User Experience with Connectivity Resilience**
The app’s **eventual connectivity strategies**, such as caching the leaderboard and saving streak data locally, ensure that core functionalities remain accessible even without internet access. This approach improves user satisfaction and solidifies the app's position as a reliable tool for promoting recycling behaviors.

By integrating these elements, the app delivers on its promise to empower users to adopt sustainable habits, support the university’s environmental goals, and create a gamified, community-driven experience that resonates with modern campus life.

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

### Type 1:

- **What is the average load time for viewing and editing a user's profile?:**  
  This is a type 1 question because it focuses on identifying performance bottlenecks in profile-related actions, ensuring a smooth and responsive user experience.

### Type 2:
- **Who has the highest score in SustainU?**: It’s type 2 because the user is going to interact with the scoreboard displayed on the app.

- **How much time do users spend on the leaderboard before navigating away or closing the app?:**  
  This is a type 2 question because it measures user engagement with the leaderboard feature, providing insights for optimizing its design and usability.


- **What percentage of users actively maintain their streak by logging recycling activities for at least seven consecutive days?:**  
  This is a type 2 question because it evaluates how well the streak feature motivates users to engage consistently, helping to enhance its effectiveness.

### Type 3 - Feature Analysis (Functionality):
- **What percentage of users provide complete personal information (career and semester) compared to those who leave these fields empty?**: This is a Type 3 question because it helps evaluate and optimize the feature by analyzing user behavior, potentially leading to changes in the profile interface or data collection strategy.


### Type 5:

- **What is the relationship between maintaining a streak and increased usage of other features, such as checking the leaderboard or recycling map?:**  
  This is a type 5 question because it combines Type 2 (user engagement analysis) and Type 3 (feature engagement evaluation) to determine if streak tracking influences broader app usage and engagement.

# Eventual connectivity strategies 

We've implemented connectivity strategies to manage various scenarios where network availability may be intermittent or lost. The primary goal is to ensure that core functionalities remain accessible and usable, even in offline conditions, by leveraging local storage and reactive network monitoring.

### Flutter & Swift
---
In both the Flutter and Swift versions of the app, we implemented the same eventual connectivity strategies to address various scenarios where network availability may be intermittent or lost. The goal is to provide a robust and seamless user experience by managing connectivity fluctuations effectively. Here are the key connectivity scenarios and design solutions for the app:

| ID Connectivity Scenario | 1 |
|--------------------------|---|
| **Event Description**    | Users attempt to access the scoreboard feature to view the top users for the first time. If they are offline, a pop-up message informs them that an internet connection is required for the initial data fetch. However, if they are online during the initial access, the app fetches the top users data from Firebase, caches it locally, and allows users to view the leaderboard offline in future sessions. |
| **System Response**      | - **When Offline (First Access):** A pop-up is displayed, notifying users that an internet connection is needed to access the Scoreboard information for the first time. <br>- **When Online (First Access):** The app fetches data from Firebase, saves the top users in cache, and displays the data on the scoreboard. For subsequent offline sessions, users can access the cached scoreboard information even without an internet connection. |
| **Possible Antipatterns**| - **Unclear Initial Requirement (Antipattern #7):** Not informing users that connectivity is necessary for initial access may lead to confusion if they try to access the scoreboard offline for the first time.<br>- **Excessive Connectivity Requirement (Antipattern #3):** Requiring an internet connection for each access after the initial fetch instead of caching the data could frustrate users in areas with limited connectivity. |
| **Caching + Retrieving Strategy** | Firebase Data Caching for Offline Availability: On the first online access, the app retrieves the top users data from Firebase, caches it locally, and automatically checks for updates when connectivity is available. The cached data allows seamless access to the scoreboard information during offline sessions. |
| **Storage Type**         | Local Device Cache (used for caching top users information retrieved from Firebase) |
| **Storage Data Type**    | Firestore documents: data format for storing top users and other details in the local cache. |

| ID Connectivity Scenario | 2 |
|--------------------------|---|
| **Event Description**    | Users attempt to update their profile information. If they are offline, a pop-up message informs them that an internet connection is required to save changes. However, if they are online during the update attempt, the app submits the changes to the server and updates the local cache for offline consistency. |
| **System Response**      | - **When Offline:** A pop-up is displayed, notifying users that an internet connection is needed to save profile changes. Changes made offline are temporarily stored locally and flagged for submission once the device is back online.<br>- **When Online:** The app submits profile updates to the server and synchronizes the updated information to the local cache for offline access. |
| **Possible Antipatterns**| - **Unclear Update Behavior (Antipattern #5):** Not informing users that changes will not be saved without connectivity could lead to confusion.<br>- **Data Loss (Antipattern #4):** Failing to temporarily store unsaved changes made offline risks losing user inputs. |
| **Caching + Retrieving Strategy** | Profile Data Synchronization for Offline Resilience: Changes made offline are queued in a temporary cache and submitted automatically once an internet connection is restored. For online updates, the server response is cached locally to ensure profile consistency during offline sessions. |
| **Storage Type**         | Local Temporary Cache (for offline edits), Persistent Cache (for server-synced profile data) |
| **Storage Data Type**    | JSON objects: used for storing user profile information locally and synchronizing with the server. |

| ID Connectivity Scenario | 3 |
|--------------------------|---|
| **Event Description**    | Users attempt to log out of the app. If they are offline, a pop-up message informs them that logging out requires an internet connection to securely update their session status on the server. If they are online, the app logs the user out and clears session data locally. |
| **System Response**      | - **When Offline:** A pop-up is displayed, notifying users that an internet connection is needed to log out securely.<br>- **When Online:** The app updates the session status on the server, clears the local session data, and redirects the user to the login screen. |
| **Possible Antipatterns**| - **Insecure Logout (Antipattern #2):** Allowing offline logout without server synchronization could lead to inconsistent session states.<br>- ** Lack of Feedback (Antipattern #6):** Failing to clearly notify users about the need for connectivity during logout may cause frustration. |
| **Caching + Retrieving Strategy** | Secure Session Management: During online sessions, logout requests synchronize with the server, ensuring session consistency. Offline logout attempts are disallowed with clear messaging to maintain secure session states. |
| **Storage Type**         | Local Session Data (cleared during logout) |
| **Storage Data Type**    | Key-value pairs: used for storing session tokens and user login states locally. |


## Photos examples:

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

### Scoreboard

![No internet](https://github.com/user-attachments/assets/91ee75ea-d401-4fc9-981d-491ec73794a8)

This is what the user sees when they don't have an internet connection, the cached scoreboard is shown.

# Flutter

## Micro-optimization Strategies

### Before Profiling 

### Micro-optimizations

### After profiling

## Local storage strategy(ies)

local storage is utilized through the StorageService class, which interacts with the device's persistent storage to store and retrieve user-related data. This allows the application to access user credentials such as email, nickname, and profile picture, even when the app is offline or the user is not actively authenticated.

First, the application uses the StorageService class to retrieve user credentials stored locally. This is crucial for loading the user's profile without requiring constant network requests, thus improving performance and offline usability.

```dart
Future<UserProfile> _loadUserProfile() async {
  Map<String, dynamic>? credentials = await _storageService.getUserCredentials();
  final email = credentials?['email'] ?? 'Unknown Email';

  // Process data from Firestore and local storage
  _localData['nickname'] = credentials?['nickname'] ?? 'Unknown User';
  _localData['email'] = email;
  _localData['profilePicture'] = credentials?['picture'];

  return UserProfile(
    nickname: _localData['nickname'],
    email: _localData['email'],
    profilePicture: _localData['profilePicture'],
  );
}
```

Local storage is utilized for the following reasons:

* **Offline Availability:** User data remains accessible even when the user is offline.
* **Performance Optimization:** Avoids unnecessary network calls to Firestore for frequently accessed data like nickname or email.
* **Session Management:** Retains essential user information between app sessions, ensuring a seamless experience.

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

To achieve eventual connectivity in Flutter we decided to implement a caching strategy in the scoreboard feature, this to improve performance and user experience.

This specifically helps with the loading times and the offline access, as the scoreboard is fetching data from Firebase but this data is not constantly being updated, the app will have in cache the information if it has loaded before. This is specifically important when connectivity is inconsistent, for offline-first experience.

In other cases it is expected to reduce network usage and Battery efficiency by avoiding the constant fetching, as accessing the server takes up high network usage which can impact performance and cause delays in mobile environments.

Expected Behavior: Once the user access the scoreboard feature the app fetches all the information to be displayed in the list view.

Behavior with eventual connectivity: When the user access for the first time to the scoreboard and has no connection to internet a pop-up will be displayed saying that should be connected to access for the first time when data should be fetched from Firebase. If the user access this feature for the first time with connectivity, all the top users information will be stored in cache, for when the user access offline he can still get the top users.


```dart
Future<void> _loadUsers() async {
    try {
      var querySnapshot = await FirebaseFirestore.instance
                  .collection('users')
                  .orderBy('points.total', descending: true)
                  .get(GetOptions(source: Source.cache));
      print("cargando usuario desde cache");
      if (_isConnected)
      {
        querySnapshot = await FirebaseFirestore.instance
                  .collection('users')
                  .orderBy('points.total', descending: true)
                  .get(GetOptions(source: Source.server));
        print("cargando usuario desde server");
      }
     // ... resto del codigo ...
```

# Swift

## Micro-optimization strategy(ies)

### Before profiling

### After profiling

## Local storage strategy(ies)
Our iOS app utilizes KeychainService for secure local storage of user data. This allows the app to access user credentials such as email, nickname, and profile picture, even when offline or not actively authenticated.

```swift
struct KeychainService {
    static let keychain = Keychain(service: "com.yourapp.SustainU")

    static func saveProfile(_ profile: UserProfile) {
        do {
            let data = try JSONEncoder().encode(profile)
            keychain["profile"] = data.base64EncodedString()
        } catch {
            print("Error saving profile: \(error)")
        }
    }

    static func loadProfile() -> UserProfile? {
        do {
            if let profileString = keychain["profile"],
               let data = Data(base64Encoded: profileString) {
                return try JSONDecoder().decode(UserProfile.self, from: data)
            }
        } catch {
            print("Error loading profile: \(error)")
        }
        return nil
    }
}
```

## Multi-threading strategy(ies)

Our iOS app uses Grand Central Dispatch (GCD) and OperationQueues to handle asynchronous operations without blocking the main UI thread. This is particularly important for operations like image processing, network requests, and database updates. For example, in the request service:

```swift
class RequestService {
    private let imageProcessingQueue = DispatchQueue(label: "com.app.imageProcessing", 
                                                   qos: .userInitiated)
    
    func sendRequest(prompt: String, photoBase64: String, completion: @escaping (String?) -> Void) {
        imageProcessingQueue.async {
            // Heavy image processing work...
            
            DispatchQueue.main.async {
                // UI updates
                completion(result)
            }
        }
    }
}
```

## Caching strategy(ies)

To achieve eventual connectivity in Swift we decided to implement a caching strategy in the scoreboard feature, this to improve performance and user experience.

This specifically helps with the loading times and the offline access, as the scoreboard is fetching data from Firebase but this data is not constantly being updated, the app will have in cache the information if it has loaded before. This is specifically important when connectivity is inconsistent, for offline-first experience.

In other cases it is expected to reduce network usage and Battery efficiency by avoiding the constant fetching, as accessing the server takes up high network usage which can impact performance and cause delays in mobile environments.

Expected Behavior: Once the user access the scoreboard feature the app fetches all the information to be displayed in the list view.

Behavior with eventual connectivity: When the user access for the first time to the scoreboard and has no connection to internet a pop-up will be displayed saying that should be connected to access for the first time when data should be fetched from Firebase. If the user access this feature for the first time with connectivity, all the top users information will be stored in cache, for when the user access offline he can still get the top users.
