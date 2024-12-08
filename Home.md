Secret Info Vault
Project Overview
Secret Info Vault is a secure web application designed for users to store and manage sensitive information such as login credentials, credit card details, and addresses. With encryption in place, all data is kept private and can only be accessed by the user who created it. This project aims to demonstrate basic web development concepts, including encryption, data storage, and user authentication.

Current Status
Account Creation: Fully functional. Users can create and manage accounts.
Login System: Working as expected. Users can log in securely.
Data Management: Users can save and view various types of sensitive information:
Login credentials (username and password)
Credit card details (card number, expiry date, CVV)
Address information (street, city, zip code, country)
Encryption: All sensitive data is encrypted before storage, ensuring security and privacy.
User-Specific Access: Data is viewable only by the logged-in user.
Features
1. Account Creation and Login
Users can securely create an account and log in using a username and password. The system ensures that no user can access another user's data.

2. Managing Information
Once logged in, users are able to store and manage the following types of sensitive data:

Login Information: Store and manage usernames and passwords for various accounts.
Credit Card Information: Securely store credit card numbers, expiry dates, and CVV codes.
Address Information: Save addresses with fields for street, city, zip code, and country.
3. Viewing Saved Information
Users can view the information they've saved, all of which is displayed in a secure, encrypted format. The data is only accessible to the logged-in user, ensuring complete privacy.

Roadmap
Planned Features
Enhanced Security: Improve encryption methods for more robust protection.
User Experience: Develop more intuitive interfaces for managing saved data.
Mobile Responsiveness: Optimize the design for mobile devices.
Password Reset Functionality: Add a feature for users to recover or reset their passwords.
Future Enhancements
Multi-Factor Authentication: Implement MFA for an additional layer of security.
Export Data: Allow users to export their saved data in a secure format.
User Profiles: Allow users to add personal details, such as a profile picture or bio.
Data Protection and Security
All sensitive information stored by users—such as login credentials, credit card information, and addresses—is encrypted before being saved in the browser’s local storage. This ensures that the data is secure, even if someone gains access to the local storage.

Encryption: Data is encrypted using a secure method before being saved.
User-Specific Access: Data can only be viewed by the user who stored it. No other users or unauthorized parties can access this information.
Local Storage: Data is stored in the browser’s local storage, ensuring it persists across sessions but remains protected through encryption.
Important Security Note: While encryption is implemented to secure data, this application is primarily for educational purposes and should not be used to store highly sensitive information in real-world scenarios.

Technologies Used
HTML: Structure and layout of the application.
CSS: Basic styling for the application.
JavaScript: Handles user interactions, data encryption, and app functionality.
LocalStorage: Saves user data persistently in the browser, using encryption to secure it.
Getting Started
To run Secret Info Vault locally:

Clone or download the repository.
Open the index.html file in a web browser.
Create an account, log in, and start saving and managing your information.
Contribution Guidelines
We welcome contributions to improve Secret Info Vault. If you would like to contribute:

Fork the repository.
Create a branch for your feature or fix.
Submit a pull request with a clear description of your changes.
License
This project is open-source and available under the MIT License.