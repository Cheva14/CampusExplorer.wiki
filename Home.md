# **CampusExplorer Tutorial**

## **Overview**

Welcome to the CampusExplorer tutorial! In this tutorial, we'll guide you through the process of setting up a mobile application that enhances the experience of navigating and exploring the campus of Grand Valley State University (GVSU). 

CampusExplorer leverages real-time location tracking, exploration tracking, and point of interest information to provide users with a seamless navigation experience on the GVSU campus. The app is designed for Android devices and utilizes Google Maps Android API, Firebase Authentication, and Firestore database for implementation.

### **Key Features:**

1. **Real-time Location Tracking:** Track user's location on the GVSU campus map.
2. **Exploration Tracker:** Keep track of the areas users have explored.
3. **Point of Interest Information:** Provide relevant information about nearby buildings or points of interest.

## **Getting Started**

To follow this tutorial, ensure you have the following software installed on your machine:

- Android Studio (latest version)
- Google Play services SDK
- Firebase SDK

You can download and install Android Studio from the [official website](https://developer.android.com/studio).

## **Step-by-step Set-Up Instructions**

- Clone this repository.
- Open Android Studio and open the project. _(Folder called CampusExplorer or CampusExplorer-main)_
- Follow any upgrade or update instructions from Android Studio
- Run the project in an Emulator with Android 28 or greater.

## **How the program works**

### **1. Integrates Google API**

- Obtains a Google Maps API key from the Google Cloud Console.
- Adds the Google Maps Android API dependency to your `build.gradle` file.
- Configures the API key in your `AndroidManifest.xml` file.

### **2. Displays a map**

- Uses the `MapFragment` in your layout XML file to display the map.
- Obtains a reference to the `GoogleMap` object and configure it.

### **3. Requests location updates**

- Uses the Fused Location Provider API to request location updates from the device.
- Implements the necessary callbacks to handle location updates.

### **4. Draws on the map**

- As the user moves, updates the map to highlight the areas they've explored.
- Utilizes the Google Maps Android API to draw circles on the map.

### **5. Displays place information**

- Uses the Places API to retrieve information about nearby places.
- Displays this information in a separate view when the user is near a point of interest.

### **6. Integrates Firebase**

- Implements Firebase Authentication to handle user profiles.
- Uses Firestore database to store user data like explored locations.

## **Further Discussion/Conclusions**

CampusExplorer is a mobile app for navigating and exploring the GVSU campus. As you continue your development journey, consider exploring alternative approaches such as using third-party components for mapping or incorporating additional features like indoor navigation. 

For further study, refer to the official documentation of Google Maps Android API and Firebase SDK. You can find the complete source code of this project on [GitHub](https://github.com/Cheva14/CampusExplorer).

## **See Also Section**

Here are some helpful resources for further learning:

- [Android Developer Documentation](https://developer.android.com/docs)
- [Google Maps Android API Documentation](https://developers.google.com/maps/documentation/android-sdk/intro)
- [Firebase Documentation](https://firebase.google.com/docs)

Happy coding! If you have any questions or need assistance, feel free to reach out to the developer community or consult the provided documentation.