# User Manual

## Overview
DineWise is designed to help users with meal planning and grocery management. The application allows:
1. Secure user authentication.
2. Easy management of grocery lists.
3. AI-powered meal plan generation based on preferences.
4. Automatic grocery extraction from Gmail.

Below are step-by-step instructions for using the application:

---

### 1. Login Page
1. Open the login page.
2. Enter your email and password.
3. Click "Sign In."
4. **If you are not a registered user**, click the "create a new account" link above the login form to navigate to the registration page.

<img src="https://github.com/HarikaPanangipalli/DineWise/blob/main/DineWise%20Images/Login%20Page.png" alt="Login" width="600">

**Expected Outcome:** 
- If login is successful, you will be redirected to the Dashboard. 
- If you are not registered, use the registration link to create an account.

---

### 2. Registration Page
1. Navigate to the registration page.
2. Enter your personal details (name, email, password).
3. Give your cooking preferences like Cuisine, Dietary Preference or any Allergies. 
4. Select the Cooking skills level
5. Click "Create Account" to create an account.

<img src="https://github.com/HarikaPanangipalli/DineWise/blob/main/DineWise%20Images/Registration%20Page.png" alt="Registration Page" width="600">

**Expected Outcome:** A confirmation message indicates successful registration, and you can proceed to login.

---

### 3. Dashboard
1. After logging in, you’ll arrive at the Dashboard.
2. This page provides quick access to all functionalities like grocery lists, meal planning, and settings.

<img src="https://github.com/HarikaPanangipalli/DineWise/blob/main/DineWise%20Images/DashBoard.png" alt="Dashboard" width="600">

**Expected Outcome:** A clean interface with navigation options for all major features.

---

### 4. Profile Settings
1. Navigate to the "Profile Settings" section from the Dashboard.
2. Update your personal information like email, name, or preferences.
3. Save changes by clicking "Edit Profile."

<img src="https://github.com/HarikaPanangipalli/DineWise/blob/main/DineWise%20Images/Profile%20Settings.png" alt="Profile Settings" width="600">

**Expected Outcome:** Profile updates are saved, and a confirmation message is displayed.

---
### 5. Extracting Groceries from Gmail
1. Select the "Extract Groceries" button.
2. Authenticate with your Gmail account to enable integration.
3. Select an email that contains a grocery list.
4. Click "Extract Grocery List."

<img src="https://github.com/HarikaPanangipalli/DineWise/blob/main/DineWise%20Images/Gmail%20selection.png" alt="Gmail Selection" width="600">
<img src="https://github.com/HarikaPanangipalli/DineWise/blob/main/DineWise%20Images/Gmail%20Authentication.png" alt="Gmail Auth" width="600">


**Expected Outcome:** Groceries are extracted from the email and added to your grocery list.


---

### 6. Managing Grocery Lists
1. Navigate to the "Grocery List" section.
2. Add groceries manually:
   - Enter the item name and quantity.
   - Click "Add Item."
3. Edit existing items:
   - Click the pencil icon next to the item.
   - Update details and save changes.
4. Remove items:
   - Click the trash icon next to the item.

<img src="https://github.com/HarikaPanangipalli/DineWise/blob/main/DineWise%20Images/Groceries%20Extraction.png" alt="Groceries extraction" width="600">

**Expected Outcome:** The grocery list dynamically updates as you add, edit, or remove items.

---


### 7. Meal Plan Generation
1. Navigate to the "Meal Planner" section.
2. Select your dietary preferences (e.g., Vegetarian, Vegan, Non-Vegetarian).
3. Choose a cuisine type (e.g., Indian, Italian, Chinese).
4. Click the "Generate Meal Plan" button.

<img src="https://github.com/HarikaPanangipalli/DineWise/blob/main/DineWise%20Images/Meal%20Generation%20Button.png" alt="Meal Generation Button" width="600">
<img src="https://github.com/HarikaPanangipalli/DineWise/blob/main/DineWise%20Images/Meal%20Plan%20generation.png" alt="Meal Plan Generation" width="600">

**Expected Outcome:** A detailed meal plan is generated using AI, tailored to your preferences and available groceries.

---

### 8. Post Extraction Review
1. After grocery extraction or meal plan generation, you can review the results in the respective sections.
2. Make any final changes to the extracted grocery list or generated meal plan.

<img src="https://github.com/HarikaPanangipalli/DineWise/blob/main/DineWise%20Images/Post%20extraction.png" alt="Post Extraction" width="600">
**Expected Outcome:** Finalized grocery lists or meal plans ready for use.

---

## Troubleshooting

### Common Issues:

- **Issue**: Email parsing fails.
  - **Solution**: Ensure Gmail API credentials are valid and properly configured.

- **Issue**: Meal plan generation fails.
  - **Solution**: Check the API key for Gemini or OpenAI in the `.env` file.

---
