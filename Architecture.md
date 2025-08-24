# Architecture

## Frontend
- Built in **Kotlin** + **XML**.  
- Material Design for a clean, calming UI.  
- Key screens: Journal editor, mood slider, gratitude prompts, calendar trends.  
- MVVM architecture pattern for separation of concerns.  

## Backend
- **Firebase Authentication** → secure login and user management.  
- **Firestore Database** → cloud storage for entries, moods, and settings.  
- **Firebase Cloud Functions** → aggregation of anonymous organizational metrics.  
- **Firebase Messaging (FCM)** → daily reminders and notifications.  
- **Offline support** → journaling works even without internet; syncs later.  

## Data Model
