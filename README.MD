# CampusFix

A mobile campus issue reporting and tracking application built with **Expo Router**, **React Native**, and **Firebase (Auth & Cloud Firestore)**.

## Functionality Log

| Feature | Status | Description & Technical Notes |
| --- | --- | --- |
| **Authentication & Session Gate** | Completed | Firebase Auth email/password sign-in and registration. Signed-out launches gate directly to the auth screen; logout uses a `"Confirm log out?"` prompt. |
| **Issue Feed & Filtering** | Completed | Real-time/pull-to-refresh feed (`app/(tabs)/index.tsx`) with status filter chips (`All`, `Open`, `In Progress`, `Resolved`) plus loading, empty, and error states. |
| **Create Issue Report** | Completed | Form submission with client-side validation and photo attachment support stored to Firestore (`services/issues.ts`). |
| **Full Issue Management (CRUD)** | Completed | Tapping any issue card opens `IssueManageModal` to cycle status (`open` → `in_progress` → `resolved`), edit title/description, or permanently delete with confirmation (`Alert.alert`). |
| **Data Consistency & Sync** | Completed | Standardized `IssueStatus` union (`'open' | 'in_progress' | 'resolved'`) with `normalizeIssueStatus`, `serverTimestamp()`, and optimistic UI updates that persist across app restarts. |
| **Standalone Android Build** | Completed | Configured EAS `preview` environment variables and compiled a standalone Android `.apk` tested via `adb install` without a Metro server. |

## Verification & Proof
- **Type Check:** `npx tsc --noEmit` exits with `0` errors.
- **Persistence:** Status updates, edits, and deletions verified across cold restarts and in Firebase Console → Firestore Database (`issues`).
- **Build Profile:** EAS Build (`android` / `preview` APK).

## Known Limitations & Next Features
- **Current Limitations:** No role-based admin/staff moderation permissions; photo attachments rely on URI storage rather than dedicated cloud bucket compression pipelines.
- **Planned Enhancements:** Push notifications on status changes, image upload optimization via Firebase Storage, and location tagging/map view for campus buildings.

## Developer
-POROL, RENIER T.
-BSIT-3D