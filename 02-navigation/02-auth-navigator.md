# AuthNavigator -- Authentication and Onboarding Routing

## Why a Dedicated Auth Navigator

The authentication navigator handles the complete pre-authentication experience: login, registration, and the multi-step onboarding flow. It is separated from the main navigator because:

- Auth screens have a different visual style (no tabs, different headers)
- Unauthenticated users should not access main app screens
- Onboarding can be resumed mid-flow if the user closes the app
- The navigator needs to handle three distinct entry points

## Screen Flow

```mermaid
flowchart TD
    subgraph Login["Login Flow (Returning User)"]
        Welcome["Welcome Screen\nOption to login or register"]
        LoginScreen["Login Screen\nEnter phone number"]
        Otp["OTP Screen\nVerify 6-digit code"]
    end

    subgraph Registration["Registration Flow (New User)"]
        Register["Register Screen\nName + phone"]
        SignupOtp["Signup OTP\nVerify code"]
        VerificationSuccess["Verification Success\nBrief confirmation"]
    end

    subgraph Onboarding["Onboarding Flow (7 Steps)"]
        RN["RegisterName\nFirst + Last name"]
        PD["PersonalDetails\nAge, height, marital status"]
        RC["ReligionCommunity\nReligion, tradition, tribe"]
        LD["LocationDetails\nCountry, state, city"]
        EP["EducationProfession\nEducation, employment, income"]
        AY["AboutYourself\nBio, hobbies"]
        UP["UploadPhoto\nProfile photos (1-6)"]
        RS["RegistrationSuccess\nCelebration screen"]
    end

    Welcome --> LoginScreen
    Welcome --> Register
    LoginScreen --> Otp
    Register --> SignupOtp
    SignupOtp --> VerificationSuccess
    VerificationSuccess --> RN
    RN --> PD --> RC --> LD --> EP --> AY --> UP --> RS
```

There are three distinct flows:

1. **Login (returning user)**: Welcome -> Login -> OTP -> Main App
2. **Registration + Full Onboarding (new user)**: Welcome -> Register -> Signup OTP -> 7 onboarding steps -> Main App
3. **Incomplete Onboarding (resume)**: Start at the step where the user left off -> remaining steps -> Main App

## Dynamic Initial Route

The most important feature of the Auth Navigator is its ability to resume registration from exactly where the user left off:

```javascript
const getInitialRoute = (profileData) => {
  if (!profileData) return 'Welcome';

  // User has started but not completed profile
  const pending = profileData.profile_completion?.pending_steps || [];

  if (pending.length > 0) {
    const STEP_TO_ROUTE = {
      'personal_details': 'PersonalDetails',
      'religion_community': 'ReligionCommunity',
      'location_details': 'LocationDetails',
      'education_profession': 'EducationProfession',
      'about_yourself': 'AboutYourself',
      'hobbies': 'HobbiesInterest',
      'photos': 'UploadPhoto'
    };
    return STEP_TO_ROUTE[pending[0]] || 'PersonalDetails';
  }

  // Fully registered user
  return 'Main';
};
```

**Why this matters:** Users often abandon registration midway. Without resume support, they would restart from Welcome every time. With resume, they pick up exactly where they left off.

## Onboarding Section Order

The onboarding steps must be completed in a fixed order. Each step requires the previous one to be complete:

```javascript
const ONBOARDING_ORDER = [
  'personal_details',      // Step 1: Basic info
  'religion_community',    // Step 2: Religion and community
  'location_details',      // Step 3: Location
  'education_profession',  // Step 4: Education and work
  'about_yourself',        // Step 5: Bio and interests
  'hobbies',               // Step 6: Hobbies
  'photos'                 // Step 7: Profile photos
];
```

Each screen calls a "save and next" function that:
1. Saves the current step data to the API
2. Checks if onboarding is complete
3. Navigates to the next step or to the main app

## Completion Auto-Sync

Once all onboarding steps are complete, the app transitions from Auth to Main navigator:

```javascript
useEffect(() => {
  if (onboardingRequired === false && isAuthenticated) {
    completeOnboarding();
    // This triggers RootNavigator to switch from Auth to Main
  }
}, [onboardingRequired, isAuthenticated]);
```

The transition is handled by the RootNavigator checking `isAuthenticated && !onboardingRequired`. When both conditions are true, it renders MainNavigator instead of AuthNavigator.

## Common Mistakes

1. **Hardcoding route names** -- If route names are hardcoded in multiple places, renaming a screen breaks the navigator. Use constants for route names.

2. **Not handling the resume case** -- If the initial route is always 'Welcome', users who left mid-registration will restart from the beginning and may abandon the app.

3. **Incorrect onboarding completion detection** -- If the app checks completion on every screen mount instead of listening for the completion event, the navigator may flash between Auth and Main screens.

4. **Missing loading state during route resolution** -- While the initial route is being determined (checking profile completion), the user should see a splash screen, not a blank screen or wrong navigator.

## Where To Go Next

- [Routing Architecture](./01-routing-architecture.md) -- Overall navigation structure
- [Registration Onboarding Flow](../05-authentication/05-registration-onboarding-flow.md) -- Detailed onboarding steps
- [Auth Context Deep Dive](../03-state-management/03-auth-context-deep-dive.md) -- How auth state drives navigation
