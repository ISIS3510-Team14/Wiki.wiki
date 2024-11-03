<div align="center">
  <img src="https://github.com/user-attachments/assets/a86f06de-727b-4a93-83be-21ee35cbeee3" width="400" />
</div>


* This is the most challenging sprint because your team must deliver a functional prototype for each chosen platform.
* This prototype must be free of eventual connectivity errors, and, therefore, it must pass the basement, elevator, and Q building tests.

# Business Questions 
### Type 1:

### Type 2:

- **What are the closest recycling points?:** It’s type 2 because the user is going to interact with the map displayed on the app.

- **How effective is the ‘Daily Reminder to Recycle’ notification in encouraging users to log recycling activity within the same day?**: This is a type 2 question because it measures user interaction with the daily notification by tracking how many users log a recycling activity after receiving it. The data helps optimize notification timing to maximize engagement,  and the notifications are shown to the user.

### Type 3:

- **How frequently do users return to the app within 24 hours of their last login?:** This is a type 3 question because it focuses on understanding user engagement with the app's core functionality. By analyzing this return frequency, the business can gauge the app's ability to retain users and make data-driven decisions on features or improvements that may increase user retention and re-engagement.

### Type 4:

### Type 5:


# Eventual Connectivity Strategies

We've implemented connectivity strategies to manage various scenarios where network availability may be intermittent or lost. The primary goal is to ensure that core functionalities remain accessible and usable, even in offline conditions, by leveraging local storage and reactive network monitoring.

## Flutter version

In the Flutter version of the app, we implement the following eventual connectivity strategies to address various scenarios where network availability may be intermittent or lost. The goal is to provide a robust and seamless user experience by managing connectivity fluctuations effectively. Here are the key connectivity scenarios and design solutions for the Flutter app:


### 1. Offline Login Access

- **Scenario:**  
  Users who have previously logged in while connected to the internet can access the app offline. Profile information and user session data are stored locally, allowing the app to verify the user's identity without an internet connection. However, if a user attempts to log in for the first time without a connection, an internet connection is required to authenticate against the Auth0 service.

- **Design Solution:**  
  - **Local Storage Strategy:** Using `shared_preferences`, the app securely saves session data, such as user credentials, tokens, and profile information. Upon launch, the app checks for existing credentials to bypass authentication if the user is offline.
  - **User Prompt:** If no credentials are found locally during the initial login, the app prompts the user to connect to the internet for first-time authentication.

- **App Behavior:**
  - **When Offline:** The app retrieves saved credentials, validates them, and allows access to offline features.
  - **When Online:** If credentials are missing or expired, the app connects to Auth0 for authentication.


### 2. Real-time Connectivity Monitoring

- **Scenario:**  
  The app monitors internet connection status in real-time. If the connection is lost while the user is on a critical screen (like the login page or submitting an action), an alert is displayed. Core functionalities that depend on an internet connection are temporarily disabled until the connection is restored. Upon reconnection, a "Back online" notification is shown, and the app resumes its normal functionality without requiring manual page refreshes.

- **Design Solution:**  
  - **Connectivity Monitoring with `connectivity_plus`:** A singleton class (e.g., `ConnectivityManager`) listens for connectivity changes using the `connectivity_plus` package. When a change in network status is detected, the app triggers appropriate actions (e.g., disabling or enabling certain functionalities).
  - **Offline Alerts:** When connectivity is lost, the app displays a non-intrusive banner or dialog informing the user of the loss of connection. Buttons such as "Login" or "Submit" are disabled during this period.
  - **Automatic Restoration:** Upon regaining connection, the app displays a "Back online" message and re-enables core functionalities without requiring the user to refresh or reload the page manually.

- **App Behavior:**
  - **When Offline:** The app displays a message indicating the loss of connectivity and disables relevant actions.
  - **When Online:** The app automatically restores the user interface and informs the user that the connection has been reestablished.

### 3. Logout with or without Internet Connection

- **Scenario:**  
  To maintain session security, users should be able to log out whether they are online or offline. If the user is online, the app processes the logout request via the Auth0 service. If the app is offline, it clears the session data locally without attempting to connect to Auth0, ensuring consistent session management.

- **Design Solution:**  
  - **Online Logout:** When an internet connection is available, the app sends a logout request to Auth0. After successful logout, the app clears locally stored credentials and navigates the user to the login page.
  - **Offline Logout:** If the app is offline, the app clears locally stored session data using the `StorageService` without attempting to contact Auth0.

- **App Behavior:**
  - **When Offline:** The app clears all session-related data locally and redirects the user to the login screen.
  - **When Online:** The app processes the logout request with Auth0 and navigates the user to the login screen upon success.

## Swift Version

### Connectivity Scenarios

We handle the following eventual connectivity scenarios:

1. **Offline Login Access:** If a user previously logged in while connected to the internet, their session data and profile information are saved locally. This allows the app to authenticate users and grant access even when they are offline. If the user tries to log in for the first time without internet, they are prompted to connect to the internet since initial authentication with the Auth0 service is required.

2. **Real-time Connectivity Monitoring:** A `ConnectivityManager` singleton monitors the internet connection status continuously. When the connection is lost, an alert is displayed in the login view, and login capabilities are disabled. Upon reconnection, the app provides a "Back online" notification and restores login functionality without requiring a manual page refresh. This ensures a seamless user experience with minimal interruptions.

3. **Logout with or without Internet Connection:** To maintain session security, logout functionality is available both online and offline. If the user is online, the logout request is processed via the Auth0 service. If the app is offline, session data is cleared locally without connecting to Auth0. This approach ensures consistent session management regardless of connectivity.

# Local Storage Strategies

## Flutter version

In the LoginScreen implementation, we utilized the StorageService to manage user credentials using a local storage strategy. This strategy employs the shared_preferences package to persist user data locally on the device. Below is an explanation of how this strategy works in conjunction with the login flow.

* **LoginScreen:** Handles user authentication and state management.
* **StorageService:** Manages storing and retrieving user credentials using shared preferences.

### Process:

1. User Authentication:

* When the user attempts to log in, the authenticate method is called. This method initiates the authentication process with Auth0, using the webAuthentication method.
* If authentication is successful, it retrieves the user's credentials (such as ID token, email, name, and other information). These credentials are decoded using JWT Decoder to extract claims (like the user's name, email, picture, etc.).

2. Saving Credentials to Local Storage:

* After decoding the credentials, the app extracts essential user information (e.g., full_name, nickname, email, last_login, and picture).
* The extracted information is stored in a Map<String, dynamic>, which is then passed to the saveUserCredentials method in the StorageService.
* The StorageService serializes this data into a JSON string using jsonEncode and saves it locally on the device using the shared_preferences package.

3. Checking for Stored Credentials:

* During the app's initialization, the _checkIfLoggedIn method in LoginScreen attempts to retrieve stored credentials by calling the getUserCredentials method from StorageService.
* The getUserCredentials method fetches the stored JSON string from shared_preferences, decodes it into a Map<String, dynamic>, and returns the result.
* If stored credentials are found, the user is automatically navigated to the /home screen, avoiding the need to log in again.

4. Handling User Logout:

* If the user logs out, the app can clear the stored credentials using the clearUserData method in StorageService. This method removes the stored JSON string from shared_preferences.

## Swift version

### Session and Profile Data Storage

To support offline access, user authentication tokens and profile data are stored locally using **Keychain**. This allows the app to access the user’s profile, display their information, and authenticate them even without internet access. We store:

- **ID Tokens** for verifying the user’s login status.
- **Profile Information** such as the user’s name, nickname, and email to personalize the experience offline.

### Key Design Decisions

The choice to use a `ConnectivityManager` singleton for real-time monitoring provides a centralized way to manage and observe connectivity status across different views. This approach ensures consistency in connectivity-dependent features throughout the app and allows us to quickly adapt to changes in network status.

The **Keychain storage** strategy was selected for security and persistence, ensuring that sensitive authentication data is stored securely on the device.

# Caching Strategies

## Flutter version
To achieve eventual connectivity in Flutter we decided to implement a caching strategy in the map feature, this to improve performance and user experience.

This specifically helps with the loading times and the offline access, as the map is fetching data from Firebase but this data is not constantly being updated, the app will have  in cache the information if it has loaded before. This is specifically important when connectivity is inconsistent, for offline-first experience.

In other cases it is expected to reduce network usage and Battery efficiency by avoiding the constant fetching, as accessing the server takes up high network usage which can impact performance and cause delays in mobile environments.

**Expected Behavior:** Once the user access the map feature the app fetches all the information to be displayed in the list view, and when accessing directly to the information of a green point takes the info that was just brought and displays it in a new view.

**Behavior with eventual connectivity:** When the user access for the first time to the map and has no connection to internet a pop-up will be displayed saying that should be connected to access for the first time when data should be fetched from Firebase. If the user access this feature for the first time with connectivity, all the GreenPoints information will be stored in cache, for when the user access he can still get access to the locations of the green points, but will get the green points in a default order that is nor according its current position.


## Swift version

To achieve eventual connectivity in Swift we decided to implement a caching strategy in the map feature, this to improve performance and user experience.

This specifically helps with the loading times and the offline access, as the map is fetching data from Firebase but this data is not constantly being updated, the app will have in cache the information if it has loaded before at least once. This is specifically important when connectivity is inconsistent, for offline-first experience.

**Expected Behavior:** Once the user access the map feature the app fetches all the information to be displayed in the list view, and when accessing directly to the information of a green point takes the info that was just brought and displays it in a new view.

**Behavior with eventual connectivity:** When the user access for the first time to the map and has no connection to internet a pop-up will be displayed saying that should be connected to access for the first time when data should be fetched from Firebase. If the user access this feature for the first time with connectivity, all the GreenPoints information will be stored in cache, for when the user access he can still get access to the locations of the green points, but will get the green points in a default order that is nor according its current position.

# Multi-Threading Strategies

# Implemented Features

## Notifications

* Daily Reminder to Recycle: This notification can be scheduled to go off every day at a specific time.
* End of Day Streak Reminder: This notification can be scheduled towards the end of the day to remind users to recycle and keep their streak.