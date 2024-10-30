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