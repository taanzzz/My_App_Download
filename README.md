<div align="center">
  
# 📖 ReadMa

### *Your Personal Reading Sanctuary*

[![React Native](https://img.shields.io/badge/React_Native-0.74+-61DAFB?style=for-the-badge&logo=react&logoColor=white)](https://reactnative.dev/)
[![Expo](https://img.shields.io/badge/Expo-SDK_51-000020?style=for-the-badge&logo=expo&logoColor=white)](https://expo.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0+-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Firebase](https://img.shields.io/badge/Firebase-Firestore-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)](https://firebase.google.com/)
[![License](https://img.shields.io/badge/License-MIT-22C55E?style=for-the-badge)](LICENSE)

<br/>

<img src="https://res.cloudinary.com/dnatiwtcj/image/upload/v1770452686/ooul3yserldp9uopke3g.jpg" width="280" alt="ReadMa Preview" style="border-radius: 20px; border: 3px solid #000;"/>

<br/>

**A beautifully crafted ebook reader app with audiobooks, reading stats, author publishing, inspirational quotes, and a stunning Neo-Brutalist design.**

[Features](#-features) •
[Tech Stack](#-tech-stack) •
[Installation](#-installation) •
[Architecture](#-architecture) •
[Contributing](#-contributing)

</div>

---

## 🌟 Overview

**ReadMa** is a premium, feature-rich mobile reading application built with React Native and Expo. It provides users with a complete reading ecosystem — from curated ebooks and audiobooks to personal libraries, reading statistics, and even the ability to become a published author.

The app features a unique **Neo-Brutalist** design language with bold typography, thick borders, offset shadows, and vibrant accent colors, creating a distinctive and memorable user experience.

---

## ✨ Features

### 📚 Core Reading Experience

| Feature | Description |
|---------|-------------|
| **📖 Ebook Library** | Browse and read curated ebooks with chapter-by-chapter navigation |
| **🎧 Audiobooks** | Listen to chapter-wise audiobooks with full playback controls |
| **📑 Reading Progress** | Automatic progress saving — never lose your place |
| **🌙 Theme Support** | Comfortable reading with Dark and Light mode themes |
| **📥 Offline Reading** | Download books for offline access |

---

### 📊 Reading Statistics & Gamification

Track your reading journey with comprehensive statistics and earn levels as you progress.

#### 🏆 Reader Level System

```
┌─────────────────────────────────────────────────────────────┐
│                     READER PROGRESSION                       │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  🌱 EXPLORER      →  First steps (0 min, 0 books)          │
│         ↓                                                    │
│  💭 THINKER       →  120 min read, 5 books finished        │
│         ↓                                                    │
│  📚 SCHOLAR       →  600 min read, 25 books finished       │
│         ↓                                                    │
│  🎓 PHILOSOPHER   →  3000 min read, 50 books finished      │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

#### 📈 Tracked Metrics

- **🔥 Current Streak** — Consecutive days of reading
- **⏱️ Total Reading Time** — Minutes spent reading
- **📖 Books Finished** — Completed books count
- **📅 Last Read Date** — Activity tracking

---

### ✍️ Author Publishing System

Become a storyteller and share your work with the world.

#### 🚀 Author Level Badges

```
┌─────────────────────────────────────────────────────────────┐
│                  COSMIC CREATOR JOURNEY                      │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  🌍 ORIGIN        →  1 approved book                        │
│         ↓                                                    │
│  🌌 NEBULA        →  5 approved books                       │
│         ↓                                                    │
│  ⭐ STELLAR       →  10 approved books                      │
│         ↓                                                    │
│  💫 SUPERNOVA     →  25 approved books                      │
│         ↓                                                    │
│  🌟 CELESTIAL     →  50+ approved books                     │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

#### Publishing Workflow

1. **📤 Upload** — Submit your ebook with cover, metadata, and content
2. **🔍 Review** — Content reviewed by moderation team
3. **✅ Approval** — Worthy content gets approved and published
4. **🏅 Badge** — Earn author badges based on approved works

---

### 📝 Quotes Section

A dedicated space for daily inspiration and wisdom.

| Feature | Description |
|---------|-------------|
| **📂 Categories** | Browse quotes by Philosophy, Motivation, Life, Love, etc. |
| **❤️ Save Favorites** | Build your personal collection of favorite quotes |
| **🎨 Customization** | Personalize how quotes appear in your reading zone |
| **📖 Reading Zone** | Dedicated, distraction-free quote viewing experience |

---

### 📚 Personal Library Management

Organize your reading life with powerful library features.

#### 🔖 Bookshelf (Readlist)

- **Bookmark books** for later reading
- **Grid/List view** toggle
- **Quick unbookmark** action
- **Stats card** showing saved count

#### 📁 Collections (MythLists)

- **Create custom collections** (up to 10)
- **Organize by genre, mood, or topic**
- **Rename and delete** collections
- **Add/remove books** from collections

---

### 📱 Built-in Reader

A powerful document reader similar to popular epub readers.

- **📂 Local File Upload** — Import ebooks from device storage
- **📄 Multiple Formats** — Support for various ebook formats
- **⚙️ Reader Settings** — Font size, line spacing, themes
- **📍 Position Memory** — Remember last reading position

---

### 🎨 Neo-Brutalist Design System

A distinctive, bold visual language that sets ReadMa apart.

#### Design Principles

```
┌─────────────────────────────────────────────────────────────┐
│                   NEO-BRUTALIST ELEMENTS                     │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ▪️ THICK BORDERS      →  2-3px solid borders              │
│  ▪️ OFFSET SHADOWS     →  Hard shadows with offset         │
│  ▪️ BOLD TYPOGRAPHY    →  Heavy weight, tight tracking     │
│  ▪️ VIBRANT COLORS     →  High contrast accent palette     │
│  ▪️ GEOMETRIC SHAPES   →  Rounded corners, clean edges     │
│  ▪️ STAMP BADGES       →  Rotated decorative labels        │
│  ▪️ DIAMOND DIVIDERS   →  Unique section separators        │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

#### 🎨 Color Palette

**Dark Mode**

| Color | Hex | Usage |
|-------|-----|-------|
| Background | `#0A0A0A` | Main background |
| Card | `#1A1A1A` | Card surfaces |
| Primary | `#00FFFF` | Cyan accent, borders |
| Secondary | `#FFD93D` | Yellow highlights |
| Tertiary | `#FF3366` | Pink/Coral accents |
| Quaternary | `#FF8C42` | Orange elements |
| Purple | `#B347FF` | Special highlights |

**Light Mode**

| Color | Hex | Usage |
|-------|-----|-------|
| Background | `#FFFCF0` | Warm cream background |
| Card | `#FFFFFF` | Card surfaces |
| Primary | `#FCD34D` | Yellow accent |
| Secondary | `#BAE6FD` | Blue highlights |
| Tertiary | `#FDA4AF` | Pink accents |
| Purple | `#C4B5FD` | Lavender elements |

---

## 🛠 Tech Stack

### Core Framework

| Technology | Version | Purpose |
|------------|---------|---------|
| **React Native** | 0.74+ | Cross-platform mobile framework |
| **Expo** | SDK 51 | Development platform & tooling |
| **TypeScript** | 5.0+ | Type-safe JavaScript |
| **Expo Router** | 3.x | File-based navigation |

### State & Data Management

| Technology | Purpose |
|------------|---------|
| **TanStack React Query** | Server state management, caching |
| **React Context** | Global state (Theme, Auth) |
| **AsyncStorage** | Local persistent storage |
| **Firebase Firestore** | Real-time database for user stats |

### UI & Animation

| Technology | Purpose |
|------------|---------|
| **React Native Animated** | Native animations |
| **Expo Linear Gradient** | Gradient backgrounds |
| **React Native Safe Area Context** | Safe area handling |
| **Ionicons** | Icon library |

### Backend & API

| Technology | Purpose |
|------------|---------|
| **Axios** | HTTP client for API calls |
| **Firebase Auth** | User authentication |
| **Cloudinary** | Image hosting & optimization |

---

## 📁 Project Structure

```
readma/
├── 📂 app/                          # Expo Router pages
│   ├── 📄 index.tsx                 # Onboarding screen
│   ├── 📄 _layout.tsx               # Root layout
│   ├── 📂 (tabs)/                   # Tab navigator
│   │   ├── 📄 _layout.tsx           # Tab layout
│   │   ├── 📄 home.tsx              # Home screen
│   │   ├── 📂 library/
│   │   │   └── 📄 index.tsx         # Library browser
│   │   ├── 📄 mylist.tsx            # Bookshelf & Collections
│   │   ├── 📂 item/
│   │   │   └── 📄 [id].tsx          # Book detail page
│   │   └── 📂 quotes/
│   │       └── 📄 index.tsx         # Quotes section
│   ├── 📂 dashboard/                # Author dashboard
│   │   ├── 📄 index.tsx             # Dashboard home
│   │   ├── 📄 my-books.tsx          # Published books
│   │   ├── 📄 upload.tsx            # Upload new book
│   │   ├── 📄 bookshelf.tsx         # Author bookshelf
│   │   └── 📄 reader.tsx            # Built-in reader
│   ├── 📄 profile.tsx               # User profile
│   └── 📄 login.tsx                 # Authentication
│
├── 📂 components/                   # Reusable components
│   ├── 📂 sidebar/
│   │   └── 📄 DashboardSidebar.tsx  # Dashboard navigation
│   ├── 📂 cards/
│   │   ├── 📄 BookCard.tsx          # Book display card
│   │   └── 📄 ListCard.tsx          # Collection card
│   ├── 📂 common/
│   │   ├── 📄 DiamondDivider.tsx    # Decorative divider
│   │   ├── 📄 StampBadge.tsx        # Rotated badge
│   │   └── 📄 EmptyState.tsx        # Empty state display
│   └── 📂 modals/
│       └── 📄 FilterModal.tsx       # Filter options
│
├── 📂 contexts/                     # React Contexts
│   ├── 📄 AuthProvider.tsx          # Authentication context
│   └── 📄 ThemeContext.tsx          # Theme management
│
├── 📂 hooks/                        # Custom React Hooks
│   ├── 📄 useAuth.ts                # Authentication hook
│   ├── 📄 useUserStats.ts           # Reader statistics (Firebase)
│   ├── 📄 useAuthorStats.ts         # Author statistics (API)
│   ├── 📄 useBackendUserStats.ts    # Backend stats sync
│   └── 📄 useUserProfile.ts         # Profile data hook
│
├── 📂 Providers/                    # App Providers
│   └── 📄 AudioProvider.tsx         # Audio playback context
│
├── 📂 api/                          # API Configuration
│   └── 📄 Axios.ts                  # Axios instance & interceptors
│
├── 📂 firebaseConfig/               # Firebase Setup
│   └── 📄 firebase.init.ts          # Firebase initialization
│
├── 📂 utils/                        # Utility Functions
│   ├── 📄 responsive.ts             # Responsive scaling helpers
│   ├── 📄 colors.ts                 # Color system utilities
│   └── 📄 storage.ts                # AsyncStorage helpers
│
├── 📂 assets/                       # Static Assets
│   ├── 📂 images/
│   ├── 📂 fonts/
│   └── 📂 animations/
│
├── 📄 app.json                      # Expo configuration
├── 📄 package.json                  # Dependencies
├── 📄 tsconfig.json                 # TypeScript config
├── 📄 babel.config.js               # Babel configuration
└── 📄 README.md                     # This file
```

---

## 🚀 Installation

### Prerequisites

- **Node.js** 18.x or higher
- **npm** 9.x or **yarn** 1.22+
- **Expo CLI** (`npm install -g expo-cli`)
- **iOS Simulator** (Mac) or **Android Emulator**
- **Expo Go** app (for physical device testing)

### Step-by-Step Setup

#### 1️⃣ Clone the Repository

```bash
git clone https://github.com/yourusername/readma.git
cd readma
```

#### 2️⃣ Install Dependencies

```bash
# Using npm
npm install

# Using yarn
yarn install
```

#### 3️⃣ Environment Configuration

Create a `.env` file in the root directory:

```env
# API Configuration
EXPO_PUBLIC_API_URL=https://your-api-url.com

# Firebase Configuration
EXPO_PUBLIC_FIREBASE_API_KEY=your_api_key
EXPO_PUBLIC_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
EXPO_PUBLIC_FIREBASE_PROJECT_ID=your_project_id
EXPO_PUBLIC_FIREBASE_STORAGE_BUCKET=your_project.appspot.com
EXPO_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
EXPO_PUBLIC_FIREBASE_APP_ID=your_app_id

# Cloudinary Configuration
EXPO_PUBLIC_CLOUDINARY_CLOUD_NAME=your_cloud_name
EXPO_PUBLIC_CLOUDINARY_UPLOAD_PRESET=your_preset
```

#### 4️⃣ Firebase Setup

1. Create a project at [Firebase Console](https://console.firebase.google.com/)
2. Enable Authentication (Email/Password, Google Sign-In)
3. Create Firestore Database
4. Add security rules:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
      
      match /stats/{document=**} {
        allow read, write: if request.auth != null && request.auth.uid == userId;
      }
    }
  }
}
```

#### 5️⃣ Start Development Server

```bash
# Start Expo development server
npx expo start

# Or with specific platform
npx expo start --ios
npx expo start --android
```

#### 6️⃣ Build for Production

```bash
# Build for iOS
eas build --platform ios

# Build for Android
eas build --platform android

# Build for both
eas build --platform all
```

---

## 📱 App Screens

### Navigation Structure

```
┌─────────────────────────────────────────────────────────────┐
│                      APP NAVIGATION                          │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│   📱 ONBOARDING (First Launch Only)                         │
│       └── 6 Pages → Get Started → Home                      │
│                                                              │
│   🏠 MAIN TABS                                               │
│       ├── 🏠 Home                                            │
│       ├── 📚 Library                                         │
│       ├── 📖 My List (Bookshelf + Collections)              │
│       ├── 💬 Quotes                                          │
│       └── 👤 Profile                                         │
│                                                              │
│   📊 DASHBOARD (Author Mode)                                 │
│       ├── 📊 Overview                                        │
│       ├── 📚 My Books                                        │
│       ├── 📖 Bookshelf                                       │
│       ├── 📱 Reader                                          │
│       ├── 📤 Upload                                          │
│       └── ⚙️ Settings                                        │
│                                                              │
│   📖 BOOK DETAIL                                             │
│       └── Read / Listen / Bookmark / Add to Collection      │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 🎯 Key Components

#### 📚 Library Screen

The main content browsing experience.

**Features:**
- Grid/List view toggle
- Category filters
- Sort options (Newest, Popular, Top Rated, A-Z)
- Content type filter (All, Audio, Text)
- Search functionality
- Featured book banner
- Pull-to-refresh

#### 📖 MyList Screen

Personal library management with two tabs.

**Readlist Tab:**
- Bookmarked books display
- Grid/List view toggle
- Quick unbookmark action
- Stats card showing saved count

**Collections Tab:**
- Create new collections (max 10)
- Rename/Delete collections
- View books in collection
- Dropdown menu actions

#### 📊 Dashboard Sidebar

Author-focused navigation with stats.

**Includes:**
- User profile display
- Reader level badge
- Author level badge
- Collapsible reading stats
- Navigation menu
- Home/Exit buttons

---

## 🔄 Data Flow

### Reading Stats Sync

```
┌─────────────────────────────────────────────────────────────┐
│                     DATA FLOW DIAGRAM                        │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│   USER READS BOOK                                            │
│         │                                                    │
│         ▼                                                    │
│   ┌─────────────────┐                                        │
│   │  Track Reading  │ ← Timer tracks reading duration        │
│   │     Time        │                                        │
│   └────────┬────────┘                                        │
│            │                                                 │
│            ▼                                                 │
│   ┌─────────────────┐     ┌─────────────────┐               │
│   │    Firebase     │────▶│   useUserStats  │               │
│   │   Firestore     │     │      Hook       │               │
│   └─────────────────┘     └────────┬────────┘               │
│                                    │                         │
│                                    ▼                         │
│                           ┌─────────────────┐               │
│                           │  Calculate New  │               │
│                           │     Level       │               │
│                           └────────┬────────┘               │
│                                    │                         │
│                                    ▼                         │
│                           ┌─────────────────┐               │
│                           │   Update UI     │               │
│                           │  (Badges, Stats)│               │
│                           └─────────────────┘               │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Bookmark Flow

```
User Action → Mutation → API Call → Invalidate Query → UI Update
     │                                                      │
     └──────────────── Optimistic Update ──────────────────┘
```

---

## 🧪 Testing

### Run Tests

```bash
# Run all tests
npm test

# Run with coverage
npm test -- --coverage

# Run specific test file
npm test -- BookCard.test.tsx
```

### Test Structure

```
__tests__/
├── components/
│   ├── BookCard.test.tsx
│   ├── ListCard.test.tsx
│   └── EmptyState.test.tsx
├── hooks/
│   ├── useUserStats.test.ts
│   └── useAuthorStats.test.ts
└── screens/
    ├── Library.test.tsx
    └── MyList.test.tsx
```

---

## 📊 Performance Optimization

### Implemented Optimizations

| Optimization | Implementation |
|--------------|----------------|
| **Memoization** | `React.memo()` on all list items |
| **Virtualization** | `FlatList` with proper `getItemLayout` |
| **Image Caching** | Cloudinary CDN with optimized formats |
| **Lazy Loading** | React Query with `staleTime` |
| **Animation** | `useNativeDriver: true` where possible |
| **Bundle Size** | Tree-shaking, code splitting |

### Performance Metrics

```
┌─────────────────────────────────────────┐
│          TARGET METRICS                  │
├─────────────────────────────────────────┤
│  First Contentful Paint   < 1.5s        │
│  Time to Interactive      < 3.0s        │
│  Frame Rate               60 FPS        │
│  Memory Usage             < 150MB       │
│  Bundle Size (JS)         < 2MB         │
└─────────────────────────────────────────┘
```

---

## 🔐 Security

### Authentication

- Firebase Authentication with JWT tokens
- Secure token storage using Expo SecureStore
- Auto-refresh mechanism for expired tokens

### Data Protection

- HTTPS-only API communication
- Input validation on all forms
- XSS protection in rendered content
- Firestore security rules for user data isolation

---

## 🌐 API Reference

### Base URL

```
Production: https://api.readma.com
Development: http://localhost:5000
```

### Endpoints

#### Content

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/content/filter` | Get filtered books |
| `GET` | `/api/content/:id` | Get book details |
| `GET` | `/api/content/my-content/:email` | Get user's published books |

#### Bookmarks

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/bookmarks` | Get user's bookmarks |
| `POST` | `/api/bookmarks` | Toggle bookmark |

#### Collections

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/lists` | Get user's collections |
| `POST` | `/api/lists` | Create new collection |
| `PATCH` | `/api/lists/:id` | Rename collection |
| `DELETE` | `/api/lists/:id` | Delete collection |

#### Feedbacks

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/feedbacks/:bookId` | Get book reviews |
| `POST` | `/api/feedbacks` | Submit review |

---

## 🤝 Contributing

We welcome contributions! Please follow these steps:

### 1️⃣ Fork & Clone

```bash
git clone https://github.com/yourusername/readma.git
cd readma
git checkout -b feature/your-feature-name
```

### 2️⃣ Code Standards

- Follow existing code patterns
- Use TypeScript with strict types
- Follow Neo-Brutalist design system
- Write meaningful commit messages
- Add comments for complex logic

### 3️⃣ Commit Convention

```
feat: Add new feature
fix: Bug fix
docs: Documentation update
style: Code style changes
refactor: Code refactoring
test: Add/update tests
chore: Maintenance tasks
```

### 4️⃣ Pull Request

- Ensure all tests pass
- Update documentation if needed
- Add screenshots for UI changes
- Request review from maintainers

---

## 📄 License

```
MIT License

Copyright (c) 2024 ReadMa

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## 📞 Contact & Support

<div align="center">

### 🌐 Connect With Us

[Website](https://readma.com) • [Email](mailto:support@readma.com) • [Twitter](https://twitter.com/readma) • [Discord](https://discord.gg/readma)

### 💖 Support the Project

If you find ReadMa helpful, please consider:

- ⭐ Star this repository
- 🐛 Report bugs and suggest features
- 📖 Contribute to documentation
- 🔀 Submit pull requests

<br/>

---

Made with 📚 and ☕ by the ReadMa Team

*"A reader lives a thousand lives before he dies."*

</div>