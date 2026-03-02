# midterm2026

## Campus Facility Booking App

## Implementation Plan (Exam Blueprint)

------------------------------------------------------------------------

## 1. Project Overview

The Campus Facility Booking App allows students to: - View available
campus facilities - Book time slots - Manage active bookings - View
booking history

This project evaluates: - State management - Business rule validation -
Conditional UI rendering - Async simulation - Local persistence - Clean
architecture

------------------------------------------------------------------------

## 2. Core Screens

### 2.1 Facility List Screen

Displays: - List of facilities (Study Room, Lab, Music Room, Sports
Court) - Capacity - Availability badge (Green / Orange / Red) - Tap to
navigate to Booking Screen

Business Rules: - Fully booked facilities appear as "Full" - Available
facilities sorted first

------------------------------------------------------------------------

### 2.2 Booking Screen

Inputs: - Date picker - Time slot selection - Purpose text field

Validation Rules: 1. No past dates allowed 2. Cannot double-book same
facility + same slot 3. Maximum 2 active bookings per student 4. Purpose
must contain at least 10 characters

Behavior: - Confirm button disabled until valid - 1.5 second loading
animation on confirmation - Snackbar confirmation message

------------------------------------------------------------------------

### 2.3 Booking History Screen

Displays: - List of bookings - Status badge: - Active - Completed -
Cancelled

Features: - Long press to cancel booking - Cancelled booking frees the
slot - Empty state UI when no bookings exist

------------------------------------------------------------------------

## 3. Business Logic Requirements

### Slot Management

-   Slot becomes unavailable once booked
-   Slot becomes available again if booking is cancelled

### Booking Limits

-   Maximum 2 active bookings
-   Prevent duplicate facility + slot + date

### Status Handling

-   Booking automatically marked as Completed if date is in the past

------------------------------------------------------------------------

## 4. State Management

Students must use one of the following: - Provider - Riverpod - Bloc

Business logic must NOT be inside UI build methods.

------------------------------------------------------------------------

## 5. Persistence Requirement

Data must persist after app restart using: - Hive - SharedPreferences -
SQLite

------------------------------------------------------------------------

## 6. Folder Structure Requirement

Project must include:

-   models/
-   screens/
-   widgets/
-   services/
-   main.dart

No single file should exceed 300 lines.

------------------------------------------------------------------------

## 6.1 Color Palette

The app uses the following color scheme, defined as constants in `main.dart`:

| Constant       | Hex       | Usage                                          |
|----------------|-----------|------------------------------------------------|
| `kMainDark`    | `#1C2732` | Main background, navigation bar                |
| `kCardDark`    | `#25333D` | Cards, input fields, dialog backgrounds        |
| `kOrangeAccel` | `#FF7029` | Accent, buttons, highlights, active states     |
| `kTextWhite`   | `#FFFFFF` | Primary text, icons, headings                  |
| `kTextGrey`    | `#AAB6BD` | Secondary text, subtitles, inactive icons      |

Design guidelines:
- **Dark Mode First**: The app runs exclusively in a dark theme for a modern, immersive feel.
- **Surface Hierarchy**: Use `kCardDark` on top of `kMainDark` to create depth.
- **Accents**: `kOrangeAccel` provides high visibility against dark backgrounds for primary actions.
- **Text Contrast**: Ensure headers use `kTextWhite` and supporting details use `kTextGrey`.
- **Status Colors**: Semantic colors (Green/Red) are preserved for success/error states, but adjusted for dark mode readability.

------------------------------------------------------------------------

## 7. Suggested Timeline (4-Hour Exam)

-   30 minutes: Explore APK
-   2.5 hours: Implement features
-   1 hour: Testing and bug fixing

------------------------------------------------------------------------

## 8. Grading Rubric

-   40% Behavior accuracy
-   20% UI accuracy
-   20% Code architecture
-   10% Persistence implementation
-   10% Surprise modification

------------------------------------------------------------------------

## 9. Surprise Modification (Post-Submission)

Choose one:

-   Add booking limit per day (max 1 per day)
-   Add facility search feature
-   Add admin mode showing total bookings per facility

------------------------------------------------------------------------

## 10. Evaluation Focus

This project evaluates: - Logical reasoning - Reverse engineering
ability - State synchronization - Clean coding practices - Handling edge
cases
