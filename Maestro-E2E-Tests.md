# 📱 End-to-End (E2E) Testing with Maestro

## Overview
This page documents the **E2E tests** implemented using **Maestro**, ensuring key user flows in the **FindMyClass** app work correctly.

##  Tested Scenarios for Release 2

### 1️⃣ Login Flow
**Purpose:** Verify that users can log in successfully.

#### Steps:
1. Open the app with a **fresh state**.
2. Tap on the **menu button** to open navigation.
3. Select **"Login"**.
4. Enter valid **email** and **password**.
5. Tap the **Login** button (by coordinates).
6. Verify redirection to the **Profile screen**.

✅ **Expected Result:** User lands on the **Profile screen** after logging in.

[![Watch the video](https://img.youtube.com/vi/CcrhRjat2kM/0.jpg)](https://youtu.be/CcrhRjat2kM)

---

### 2️⃣ Registration Flow
**Purpose:** Verify that users can register successfully.

#### Steps:
1. Navigate to the **Register page**.
2. Fill in **First Name, Last Name, Email, Password**.
3. Tap **Register**.
4. Verify success message.
5. Ensure redirection to the **Login page**.

✅ **Expected Result:** User gets redirected to **Login screen**.

[![Watch the video](https://img.youtube.com/vi/tX7Nkw2SuUk/0.jpg)](https://youtu.be/tX7Nkw2SuUk)

---

### 3️⃣ Profile Navigation
**Purpose:** Ensure users can access their profile after logging in.

#### Steps:
1. Tap **"My Profile"** in the menu.
2. Verify the **Profile page** loads.
3. Ensure the **user's name & email** are displayed.
4. Verify the **Schedule link** is present.

✅ **Expected Result:** Profile page loads with user details and the schedule link.

![Watch the video](https://img.youtube.com/vi/87fbgPomP1Q/0.jpg)](https://youtu.be/87fbgPomP1Q)

---

### 4️⃣ Profile Picture Upload
**Purpose:** Ensure users can upload a profile picture.

#### Steps:
1. Navigate to **Profile page**.
2. Tap **Change Photo**.
3. Select an image from the gallery.
4. Confirm the new image appears.

✅ **Expected Result:** Profile picture updates successfully.

[![Watch the video](https://img.youtube.com/vi/uOshIFtpKLI/0.jpg)](https://youtu.be/uOshIFtpKLI)

---

### 5️⃣ Google Calendar Fetch
**Purpose:** Validate that the **Google Calendar API** fetches and displays events.

#### Steps:
1. Open the **Schedule page**.
2. Check if **Google Calendar events** are fetched.
3. Verify events are displayed **in order**.

✅ **Expected Result:** Events are fetched and shown correctly.

[![Watch the video](https://img.youtube.com/vi/covuH2tvbIc/0.jpg)](https://youtu.be/covuH2tvbIc)

---

### 6️⃣ Campus Navigation
**Purpose:** Ensure users can navigate the campus map.

#### Steps:
1. Open the **Campus Map page**.
2. Verify buildings and locations load properly.

✅ **Expected Result:** Campus navigation works without errors.

[![Watch the video](https://img.youtube.com/vi/3EH4hOVizwI/0.jpg)](https://youtu.be/3EH4hOVizwI)

---

### 7️⃣ Shuttle Bus Tracking
**Purpose:** Ensure users can track shuttle bus routes.

#### Steps:
1. Navigate to the **Shuttle Tracking page**.
2. Verify that shuttle routes are displayed.

✅ **Expected Result:** Shuttle tracking data appears correctly.

[![Watch the video](https://img.youtube.com/vi/Sfyhx2NWFOc/0.jpg)](https://youtu.be/Sfyhx2NWFOc)

---

### 8️⃣ Search Functionality
**Purpose:** Ensure users can search for buildings and locations.

#### Steps:
1. Navigate to the **Search bar**.
2. Enter a building name.
3. Verify that results are displayed.

✅ **Expected Result:** The correct locations appear in search results.

[![Watch the video](https://img.youtube.com/vi/rFa5cS3GSw0/0.jpg)](https://youtu.be/rFa5cS3GSw0)

---

### 9️⃣ Chatbot UI Test
**Purpose:** Ensure the chatbot UI functions properly.

#### Steps:
1. Open the **chatbot**.
2. Send a message (e.g., "Hi").
3. Verify the chatbot responds.
4. Close the chatbot.

✅ **Expected Result:** Chatbot works correctly.

[![Watch the video](https://img.youtube.com/vi/LgxBoR2WS9I/0.jpg)](https://youtu.be/LgxBoR2WS9I)

---

##  Tested Scenarios for Release 3

## 🔟 Fetching from Different Google Calendars
**Purpose:** Verify the app fetches and displays events from different linked Google Calendars.

#### Steps:
1. Navigate to the **Schedule page**.
2. Tap on **"Sync Calendar"**.
3. Select a **Google Account** from the displayed list.
4. Select a **specific calendar** from the Google account.
5. Confirm that events from the selected calendar are displayed.

✅ **Expected Result:** Events from different calendars are fetched and displayed correctly.

[![Watch the video](https://img.youtube.com/vi/QXP6sInyFb8/0.jpg)](https://youtu.be/QXP6sInyFb8)

---

## 1️⃣1️⃣ Next Class Directions Test
**Purpose:** Ensure users can access directions to their next class.

#### Steps:
1. Navigate to the **Home page**.
2. Tap on the button labeled **"Next Class"** (coordinates or button ID).
3. Verify that the app shows the destination and the route clearly on the map.

✅ **Expected Result:** User sees clear directions and route to the next class.

[![Watch the video](https://img.youtube.com/vi/DnAEOfw4v-A/0.jpg)](https://youtu.be/DnAEOfw4v-A)

## 1️⃣2️⃣ Indoor Directions in Building
**Purpose:** Ensure users can get indoor directions within campus buildings.

#### Steps:
1. Navigate to the **Campus Map page**.
2. Select a **building** from the list or map.
3. Choose a **room or indoor location** within the building.
4. Verify the indoor navigation path is clearly shown.

✅ **Expected Result:** Clear indoor directions within the selected building are displayed correctly.

[![Watch the video](https://img.youtube.com/vi/GrUIsRhok2I/0.jpg)](https://youtu.be/GrUIsRhok2I)

---

## 1️⃣3️⃣ Smart Planner Functionality
**Purpose:** Verify that the Smart Planner suggests efficient routes based on the user's schedule.

#### Steps:
1. Open the **Smart Planner page**.
2. Verify the planner fetches and displays the user's daily schedule.
3. Confirm route suggestions between classes are logical and time-efficient.

✅ **Expected Result:** Planner accurately suggests optimized routes according to the user's schedule.

[![Watch the video](https://img.youtube.com/vi/vVfURwUcOCs/0.jpg)](https://youtu.be/vVfURwUcOCs)

## 🛠 Running the Tests
To run **all E2E tests**, use:

```sh
maestro test maestro/