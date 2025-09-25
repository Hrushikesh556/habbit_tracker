# Micro Habit Tracker 🔥

A simple, offline-only habit tracking app that allows users to focus on one key habit, track streaks locally, and stay motivated with fun visuals like flames and stars — without needing an account or backend.

## Features ✨

- **One Habit Focus**: Track a single habit to maintain focus and consistency
- **Offline-First**: All data stored locally on your device - no internet required
- **Streak Tracking**: Visual flame animations for maintaining streaks
- **Milestone Celebrations**: Star animations for 7, 30, 100+ day milestones
- **Calendar History**: View your progress in a beautiful calendar interface
- **Data Export**: Export your habit data as CSV files
- **Privacy-First**: No accounts, no cloud sync, your data stays on your device
- **Beautiful UI**: Clean, modern interface inspired by the provided designs

## Screenshots 📱

The app includes:
- **Splash Screen**: Welcome screen with animated logo and tagline
- **Habit Setup**: Create your habit with name and emoji selection
- **Dashboard**: Track your streak with visual feedback and mark daily progress
- **History**: Calendar view showing completed and missed days
- **Settings**: Export data, reset habit, and toggle dark mode (coming soon)

## Getting Started 🚀

### Prerequisites

- Flutter SDK (3.0.0 or higher)
- Android Studio or VS Code with Flutter extensions
- Android device or emulator for testing

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd micro_habit_tracker
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Run the app**
   ```bash
   flutter run
   ```

### Building for Production

**Android APK:**
```bash
flutter build apk --release
```

**Android App Bundle:**
```bash
flutter build appbundle --release
```

## App Architecture 🏗️

### Core Components

- **Main App**: Entry point with initialization logic
- **Splash Screen**: Animated welcome screen
- **Habit Setup**: Onboarding flow for creating habits
- **Dashboard**: Main tracking interface with streak display
- **History Screen**: Calendar view of habit progress
- **Settings Screen**: Data export and app configuration

### Data Storage

- **SharedPreferences**: Stores habit name, emoji, and app settings
- **SQLite**: Stores daily habit entries and completion status
- **Local Files**: CSV export functionality

### Key Services

- **HabitService**: Core business logic for habit tracking
  - Streak calculation
  - Data persistence
  - CSV export
  - Monthly statistics

## Design System 🎨

### Colors
- **Primary**: `#FFEB00` (Bright Yellow)
- **Background**: `#F8F9FA` (Light Grey)
- **Text**: `#2D3748` (Dark Grey)
- **Secondary Text**: `#4A5568` (Medium Grey)
- **Success**: `#48BB78` (Green)
- **Warning**: `#ED8936` (Orange)

### Typography
- **Font Family**: Inter (system fallback)
- **Headings**: Bold, 18-32px
- **Body**: Regular, 14-16px
- **Captions**: Regular, 12-14px

## Features in Detail 🔍

### Streak Tracking
- Automatic streak calculation based on consecutive completed days
- Visual flame animations when maintaining streaks
- Star burst animations for milestone achievements (7, 30, 100+ days)

### Data Export
- Export habit history as CSV files
- Includes date, completion status, habit name, and emoji
- Share functionality for easy data backup

### Offline Functionality
- Complete offline operation
- Local data storage using SQLite
- No internet connection required
- Data persists between app sessions

## Future Enhancements 🚀

- **Dark Mode**: Complete dark theme implementation
- **Custom Reminders**: Local notifications for daily habit reminders
- **Custom Themes**: Unlock different UI themes via milestones
- **Advanced Analytics**: More detailed progress insights
- **Habit Templates**: Pre-defined habit suggestions

## Privacy & Security 🔒

- **No Data Collection**: App doesn't collect any personal information
- **Local Storage Only**: All data stays on your device
- **No Backend**: No servers or cloud services involved
- **GDPR Compliant**: No external data processing

## Contributing 🤝

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License 📄

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Support 💬

If you encounter any issues or have suggestions, please:
1. Check the existing issues
2. Create a new issue with detailed information
3. Include device information and steps to reproduce

---

**Built with ❤️ using Flutter**

*"One habit, endless progress."* 🔥