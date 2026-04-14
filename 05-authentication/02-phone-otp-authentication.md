# Phone OTP Authentication -- Secure, Simple Login

## Why Phone + OTP Authentication

In many markets (especially Africa, Southeast Asia), phone numbers are more universal identifiers than email addresses. Many users have a phone but not an email. Phone-based authentication with OTP (one-time password) is:

- **Familiar** -- Users already receive SMS codes from their bank, Uber, WhatsApp
- **Accessible** -- No email account required
- **Secure** -- OTPs are short-lived (5 minutes) and single-use
- **Simple** -- No passwords to remember or reset

The tradeoff is SMS delivery can be delayed, unreliable in some regions, and costs money per message. The app handles this with timeout states, resend capabilities, and TOTP (time-based OTP) fallback.

## Authentication Flow

```mermaid
flowchart TD
    subgraph Login["Login Flow"]
        L_Phone["Enter Phone Number\n+ country code"]
        L_Validate["Validate phone\nFormat check"]
        L_Send["POST /auth/login/send-otp/\nSend SMS with 6-digit code"]
        L_OTP["Enter OTP\n6 digits, auto-submit"]
        L_Verify["POST /auth/login/verify-otp/\nCheck code"]
        L_Success["Store tokens\nNavigate to Main App"]
    end

    subgraph Register["Registration Flow"]
        R_Phone["Enter Phone + Name"]
        R_Validate["Validate fields"]
        R_Send["POST /auth/registration/\nSend registration OTP"]
        R_OTP["Enter OTP\n6 digits"]
        R_Verify["POST /auth/registration/verify/"]
        R_Success["Start Onboarding\nNavigate to first step"]
    end

    subgraph EdgeCases["Edge Case Handling"]
        Error["API Error\nShow message + retry"]
        Timeout["OTP Timeout\nResend button"]
        WrongOTP["Wrong Code\nShow error, clear field"]
        NotRegistered["Phone not found\nRedirect to registration"]
        AlreadyExists["Phone registered\nRedirect to login"]
    end

    Login -->|"Phone not found"| NotRegistered
    NotRegistered --> Register
    Register -->|"Phone exists"| AlreadyExists
    AlreadyExists --> Login
    Login --> EdgeCases
    Register --> EdgeCases
```

## Hook Architecture

Each auth action (login, register, OTP verification) has a dedicated hook. This keeps each hook focused and testable.

### useLogin Hook

Handles phone input, validation, and the initial OTP request:

```javascript
const useLogin = (onSuccess) => {
  const [formData, setFormData] = useState({
    phoneNumber: '',
    countryCode: '+243',  // Default to Congo
  });
  const [errors, setErrors] = useState({ phoneNumber: '', general: '' });
  const [isLoading, setIsLoading] = useState(false);
  const isMounted = useRef(true);

  // Cleanup on unmount
  useEffect(() => {
    isMounted.current = true;
    return () => { isMounted.current = false; };
  }, []);

  // Client-side validation
  const validate = useCallback(() => {
    if (!formData.phoneNumber.trim()) {
      setErrors(p => ({ ...p, phoneNumber: 'Phone number is required' }));
      return false;
    }
    if (formData.phoneNumber.replace(/\D/g, '').length < 9) {
      setErrors(p => ({ ...p, phoneNumber: 'Enter a valid phone number (min 9 digits)' }));
      return false;
    }
    return true;
  }, [formData]);

  // Send OTP to the phone number
  const handleLogin = useCallback(() => {
    if (!validate()) return;

    setIsLoading(true);
    setErrors({ phoneNumber: '', general: '' });

    authService.loginSendOtp({
      country_code: formData.countryCode,
      phone_number: formData.phoneNumber
    })
    .then(res => {
      if (!isMounted.current) return;

      if (!res.ok) {
        // If user is not registered, redirect to registration
        if (res.data?.is_not_registered) {
          onSuccess({ ...formData, isRegistration: true });
          return;
        }
        setErrors(p => ({ ...p, general: res.message }));
        return;
      }

      onSuccess({ ...formData, isRegistration: false });
    })
    .catch(() => {
      if (isMounted.current) {
        setErrors(p => ({ ...p, general: 'Network error. Please try again.' }));
      }
    })
    .finally(() => {
      if (isMounted.current) setIsLoading(false);
    });
  }, [formData, validate, onSuccess]);

  const updateField = useCallback((field, value) => {
    setFormData(prev => ({ ...prev, [field]: value }));
    if (errors[field]) setErrors(p => ({ ...p, [field]: '' }));
  }, [errors]);

  return { formData, errors, isLoading, updateField, handleLogin };
};
```

### useRegister Hook

Same pattern as login but includes name fields:

```javascript
const useRegister = (onSuccess) => {
  // Same structure as useLogin but with:
  // - Additional fields: first_name, last_name
  // - Different API call: authService.registration()
  // - On success: redirects to onboarding (not main app)
  // - Returns registration draft data for the onboarding flow
};
```

### useOtp Hook

Handles the 6-digit code entry and verification:

```javascript
const useOtp = (phoneNumber, countryCode, isRegistration, onSuccess) => {
  const { login } = useAuth();
  const [otp, setOtp] = useState('');
  const [isLoading, setIsLoading] = useState(false);
  const [error, setError] = useState('');
  const [timer, setTimer] = useState(60); // 60-second resend timer

  // Resend timer countdown
  useEffect(() => {
    if (timer <= 0) return;
    const interval = setInterval(() => {
      setTimer(prev => Math.max(0, prev - 1));
    }, 1000);
    return () => clearInterval(interval);
  }, [timer]);

  // Auto-verify when 6 digits entered
  useEffect(() => {
    if (otp.length === 6) {
      handleVerifyOtp();
    }
  }, [otp]);

  const handleVerifyOtp = useCallback(() => {
    setIsLoading(true);
    setError('');

    const verifyFn = isRegistration
      ? authService.verifyRegistrationOtp
      : authService.loginVerifyOtp;

    verifyFn({
      country_code: countryCode,
      phone_number: phoneNumber,
      otp: otp
    })
    .then(res => {
      if (res.ok) {
        if (isRegistration) {
          onSuccess(res.data);  // Go to onboarding
        } else {
          login(res.data).then(() => onSuccess());  // Go to main app
        }
      } else {
        setError(res.message || 'Invalid verification code');
        setOtp('');  // Clear for retry
      }
    })
    .finally(() => setIsLoading(false));
  }, [otp, phoneNumber, countryCode, isRegistration, login, onSuccess]);

  const handleResend = useCallback(() => {
    setTimer(60);
    setError('');
    // Resend OTP API call
    const resendFn = isRegistration
      ? () => authService.registration({ phone_number: phoneNumber })
      : () => authService.loginSendOtp({ country_code: countryCode, phone_number: phoneNumber });

    resendFn().catch(() => {});
  }, [phoneNumber, countryCode, isRegistration]);

  return { otp, setOtp, isLoading, error, timer, handleVerifyOtp, handleResend };
};
```

## The isMounted Ref Pattern

A critical pattern used in all auth hooks:

```javascript
const isMounted = useRef(true);

useEffect(() => {
  isMounted.current = true;
  return () => { isMounted.current = false; };
}, []);

// In async callbacks:
.then(res => {
  if (!isMounted.current) return;  // Don't update state if unmounted
  setState(res);
})
```

**Why this matters:** If the user navigates away from the OTP screen while the verification request is in flight, the callback tries to set state on an unmounted component. React warns about this and it can cause memory leaks. The isMounted guard prevents this.

## Key Design Decisions

| Decision | Why |
|----------|-----|
| Separate hooks for login, register, OTP | Each hook is focused (single responsibility), testable independently, and reusable |
| OTP auto-verifies on 6 digits | Users do not need to press a button. Faster flow |
| 60-second resend timer | Prevents SMS spam. Users cannot request unlimited OTPs |
| Phone format validation on client | Catches typos before API call. Saves time and API cost |
| Redirect to registration if phone not found | Handles the common case of users accidentally using login for new accounts |

## Common Mistakes

1. **No mounted guard in async callbacks** -- Without `isMounted.current`, state updates on unmounted components cause React warnings and potential memory leaks.

2. **Not handling the "phone not found" case** -- If a new user enters an unregistered phone on the login screen, the app should redirect to registration. Without this, the user sees a generic error and may abandon the app.

3. **Sending OTP on every keypress** -- The send OTP call should only fire on form submission. A debounce is not enough because each OTP costs money.

4. **No resend cooldown** -- Without a 60-second timer, users can request unlimited OTPs, which costs money and may trigger anti-spam measures.

## Where To Go Next

- [Auth Flow Overview](./01-auth-flow-overview.md) -- Complete authentication architecture
- [Registration Onboarding Flow](./05-registration-onboarding-flow.md) -- What happens after OTP verification
- [Session Restore Flow](./04-session-restore-flow.md) -- How the app restores auth on launch
