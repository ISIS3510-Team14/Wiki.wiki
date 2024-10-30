<div align="center">
  <img src="https://github.com/user-attachments/assets/a86f06de-727b-4a93-83be-21ee35cbeee3" width="400" />
</div>


* This is the most challenging sprint because your team must deliver a functional prototype for each chosen platform.
* This prototype must be free of eventual connectivity errors, and, therefore, it must pass the basement, elevator, and Q building tests.

# Business Questions 
### Type 1:

### Type 2:

### Type 3:

- **How frequently do users return to the app within 24 hours of their last login?** This is a type 3 question because it focuses on understanding user engagement with the app's core functionality. By analyzing this return frequency, the business can gauge the app's ability to retain users and make data-driven decisions on features or improvements that may increase user retention and re-engagement.

### Type 4:

### Type 5:


# Eventual Connectivity Strategies

We've implemented connectivity strategies to manage various scenarios where network availability may be intermittent or lost. The primary goal is to ensure that core functionalities remain accessible and usable, even in offline conditions, by leveraging local storage and reactive network monitoring.

## Flutter version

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

# Multi-Threading Strategies