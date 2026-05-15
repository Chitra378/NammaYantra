# NammaYantra - Project Details Report

## 1. Project Overview
**Name:** Namma-Yantra Share
**Type:** Android Mobile Application
**Purpose:** A peer-to-peer machinery rental application designed specifically for small-scale farmers to easily access, rent, and share agricultural equipment (Tractors, Harvesters, Sprayers, etc.).

## 2. Technology Stack
- **Language:** Kotlin
- **Platform:** Android (Min SDK 24, Target SDK 36)
- **UI Framework:** Android XML Layouts, Material Design
- **Backend Service:** Firebase Realtime Database
- **Build System:** Gradle (Kotlin DSL)
- **Architecture:** Standard Android Activities & Adapters

## 3. Core Features

### 3.1. Machine Listing & Discovery
- The home screen displays a list of available agricultural machines.
- Machine details include Name, Type, Hourly/Daily Rates, Distance, Condition Rating, and Last Service Date.
- Custom vector icons visually distinguish machine types (Tractor, Harvester, Sprayer).

### 3.2. Machine Booking & Price Calculation
- Users can view detailed information about a selected machine.
- A built-in calculator allows users to estimate rental costs based on:
  - Rental Type: Hourly or Daily
  - Duration: Number of hours or days
- Users can select a specific date for their rental request using a built-in calendar picker.

### 3.3. Rental Request Management
- Once a machine is booked, the rental request is submitted to Firebase in real-time.
- Users can track their requested bookings on the "Requests" page.
- Requests show the Machine Name, Rental Duration, Total Price, Selected Date, and current Status (e.g., Pending, Approved).

## 4. Data Models

### 4.1. Machine Model
Stores details about the available equipment:
- `id`: Unique identifier (String)
- `name`: Name of the machine (String)
- `type`: Category (e.g., Tractor, Harvester) (String)
- `hourlyRate`: Cost per hour (Double)
- `dailyRate`: Cost per day (Double)
- `distanceKm`: Proximity to the user (Double)
- `conditionRating`: Rating out of 5.0 (Double)
- `lastServiceDate`: Last maintenance date (String)
- `isAvailable`: Availability status (Boolean)

### 4.2. Request Model
Stores details about user rental bookings:
- `id`: Unique identifier (String)
- `machineId`: Reference to the rented machine (String)
- `machineName`: Name of the machine (String)
- `durationValue`: Rental length (Int)
- `rentalType`: Hourly or Daily (String)
- `totalPrice`: Calculated total cost (Double)
- `selectedDate`: Date of rental (String)
- `status`: Current request status (e.g., Pending) (String)

## 5. Firebase Integration
The application uses Firebase Realtime Database for storing and syncing data:
- `/machines`: Node storing all available machines. The app automatically seeds mock data if this node is empty.
- `/requests`: Node storing all user rental requests. Real-time listeners ensure that the Requests page updates instantly when a new booking is made.

## 6. Future Enhancements (Roadmap)
- **User Authentication:** Implementing Firebase Auth for secure user profiles (Farmers vs. Equipment Owners).
- **Payment Gateway Integration:** Supporting in-app digital payments.
- **Location Services:** Integrating Google Maps to show exact machine locations.
- **Push Notifications:** Alerting users when their request status changes.
- **Image Uploads:** Utilizing Firebase Storage for real machine photos instead of placeholders.
