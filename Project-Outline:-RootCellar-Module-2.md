Welcome to the root-cellar wiki!
# Project Outline – Root Cellar (Module 2)

## Overview & Purpose
**Root Cellar** helps home cooks and homesteaders reduce food waste and save money by tracking freezer/pantry items and sending expiration reminders.  
**Motivation:** Support healthier home cooking and T1D carb awareness by keeping nutrition info handy for homemade meals.

## Target Users & Core Scenarios
- Busy families/students: batch-cook, freeze half, get reminders before expiry.
- Homesteaders/preppers: track preserved foods (canned goods, jerky) by location.
- T1D: see basic carbs/nutrition alongside ingredients.

## Scope for Module 2 (MVP)
- **Activities:** `MainActivity` (meals list), `AddMealActivity` (add/edit, returns result), `MealDetailActivity` (hosts fragments; may be dialog-styled).
- **Fragments:** `IngredientsFragment`, `NutritionFragment` (carbs).
- **Intents:** Navigate between activities; share meal info.
- **Styles/Themes:** Material (light/dark); optionally hide title bar.
- **Dialogs:** Confirm delete; simple “Saving…” progress UI.
- **Notifications:** Alert before `expiresOn`.
- **Lifecycle proof:** Add `Log.d()` in Activity/Fragment callbacks for screenshots.

## Data Model (starter)
**Meal:** `id`, `name`, `storageType` (FREEZER/PANTRY), `cookedOn`, `expiresOn`, `ingredients[]`, `carbsG`, `notes`, `qty`.

## Visual Design
Brand: **Root Cellar — “Preserve what you grow. Track what you store.”**  
Cards for meal list • FAB = Add Meal • Tabs for fragments • Light/Dark theme.

## Tools
Android Studio (Java, Gradle) • Emulator • GitHub (repo, README, Wiki) • (CI later if time).

## Milestones
Week 2: Outline + setup wiki, README, basic project plan.  
Week 3: Push code to GitHub Classroom; main list + add flow + theme + lifecycle logs.

## Submission (Module 2)
- Wiki outline page (this page) + instructional page with screenshots.
- README link + downloadable copy.

## References (APA)
-Codemagic. (2021). *What is CI and how to set up your CI pipeline*. https://blog.codemagic.io/what-is-ci-and-how-to-setup-your-ci-pipeline/  
-Farheen, S. (2016). *Android application development: Things to consider*. https://yourstory.com/mystory/f1b102c527-android-application-de  
-Google. (n.d.). *Continuous integration*. https://developer.android.com/studio/projects/continuous-integration  
-Moreira, L. (2020). *3 CI options for Android projects*. https://dev.to/levimoreira/3-ci-options-for-android-projects-ohf  
-TechBeacon. (n.d.). *5 steps to building a cloud-ready application architecture*. https://techbeacon.com/enterprise-it/5-steps-building-cloud-ready-application-architecture