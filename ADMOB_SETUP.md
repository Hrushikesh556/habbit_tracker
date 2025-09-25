# AdMob Integration Setup Guide

This guide will help you set up AdMob monetization for your Flutter habit tracker app.

## 🚀 Quick Start

### 1. Create AdMob Account
1. Go to [AdMob Console](https://apps.admob.com/)
2. Sign in with your Google account
3. Create a new app or link an existing one

### 2. Get Your Ad Unit IDs
1. In AdMob Console, go to your app
2. Navigate to "Ad units" section
3. Create new ad units:
   - **Banner Ad Unit**: For banner ads at the bottom of screens
   - **Interstitial Ad Unit**: For full-screen ads between actions

### 3. Update Ad Unit IDs
Replace the test ad unit IDs in `lib/services/admob_service.dart`:

```dart
// Replace these with your actual Ad Unit IDs
static const String _bannerAdUnitId = Platform.isAndroid
    ? 'ca-app-pub-XXXXXXXXXXXXXXXX/XXXXXXXXXX' // Your Android banner ID
    : 'ca-app-pub-XXXXXXXXXXXXXXXX/XXXXXXXXXX'; // Your iOS banner ID
    
static const String _interstitialAdUnitId = Platform.isAndroid
    ? 'ca-app-pub-XXXXXXXXXXXXXXXX/XXXXXXXXXX' // Your Android interstitial ID
    : 'ca-app-pub-XXXXXXXXXXXXXXXX/XXXXXXXXXX'; // Your iOS interstitial ID
```

### 4. Update App IDs
Replace the test app IDs in configuration files:

**Android** (`android/app/src/main/AndroidManifest.xml`):
```xml
<meta-data
    android:name="com.google.android.gms.ads.APPLICATION_ID"
    android:value="ca-app-pub-XXXXXXXXXXXXXXXX~XXXXXXXXXX"/>
```

**iOS** (`ios/Runner/Info.plist`):
```xml
<key>GADApplicationIdentifier</key>
<string>ca-app-pub-XXXXXXXXXXXXXXXX~XXXXXXXXXX</string>
```

## 📱 Ad Placement Strategy

### Banner Ads
- **Dashboard Screen**: Bottom of screen, above navigation bar
- **Settings Screen**: Bottom of screen
- **History Screen**: Bottom of screen

### Interstitial Ads
- **Habit Completion**: Every 3rd habit completion
- **Data Export**: After successful data export
- **Month Navigation**: Occasionally when navigating between months in history

## 🔧 Configuration Details

### AdMob Service (`lib/services/admob_service.dart`)
- Handles ad initialization
- Manages banner and interstitial ad creation
- Provides centralized ad management

### Banner Ad Widget (`lib/widgets/banner_ad_widget.dart`)
- Reusable banner ad component
- Handles ad loading and error states
- Responsive design

### Ad Integration Points
1. **Main App**: AdMob initialization on app start
2. **Dashboard**: Banner ad + interstitial on habit completion
3. **Settings**: Banner ad + interstitial on data export
4. **History**: Banner ad + interstitial on month navigation

## 🧪 Testing

### Test Ad Unit IDs
The app currently uses Google's test ad unit IDs for development:
- **Android Banner**: `ca-app-pub-3940256099942544/6300978111`
- **iOS Banner**: `ca-app-pub-3940256099942544/2934735716`
- **Android Interstitial**: `ca-app-pub-3940256099942544/1033173712`
- **iOS Interstitial**: `ca-app-pub-3940256099942544/4411468910`

### Testing Checklist
- [ ] Banner ads appear on all screens
- [ ] Interstitial ads show at appropriate times
- [ ] Ads load without errors
- [ ] App functionality remains intact
- [ ] No crashes or performance issues

## 📊 Revenue Optimization Tips

### Ad Frequency
- **Banner Ads**: Always visible (non-intrusive)
- **Interstitial Ads**: Strategic timing to avoid user frustration
  - After positive actions (habit completion)
  - During natural breaks (month navigation)
  - After data operations (export)

### User Experience
- Ads don't interfere with core functionality
- Interstitial ads have 2-second delay to avoid immediate interruption
- Banner ads are positioned to not block important content

## 🚨 Important Notes

### Before Publishing
1. **Replace all test ad unit IDs** with your production IDs
2. **Test thoroughly** on both Android and iOS
3. **Review AdMob policies** to ensure compliance
4. **Monitor ad performance** in AdMob console

### AdMob Policies
- Ensure your app content complies with AdMob policies
- Don't encourage users to click ads
- Provide clear value to users beyond ads
- Maintain good user experience

## 🔄 Maintenance

### Regular Tasks
- Monitor ad performance in AdMob console
- Update ad unit IDs if needed
- Test ad functionality after app updates
- Review and optimize ad placement based on user feedback

### Troubleshooting
- Check AdMob console for ad serving issues
- Verify ad unit IDs are correct
- Ensure proper internet connectivity
- Review app logs for ad-related errors

## 📈 Expected Results

With proper implementation, you can expect:
- **Banner Ads**: Consistent revenue from engaged users
- **Interstitial Ads**: Higher revenue per impression
- **User Retention**: Minimal impact on user experience
- **Revenue Growth**: Steady increase as user base grows

## 🆘 Support

If you encounter issues:
1. Check AdMob console for error messages
2. Review Flutter logs for ad-related errors
3. Verify all configuration steps are completed
4. Test with different ad unit IDs
5. Consult AdMob documentation for specific issues

---

**Remember**: Always test with your actual AdMob account and ad unit IDs before publishing to app stores!








