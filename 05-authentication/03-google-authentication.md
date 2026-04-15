# Google Authentication

## Flow

Google Sign-In is implemented as an alternative to phone OTP. The flow:

1.  User taps "Sign in with Google"
2.  Google OAuth returns an ID token
3.  ID token is sent to the backend
4.  Backend validates and returns auth tokens
5.  Tokens are stored via the same login mechanism

## Hook

```typescript
const useGoogleAuth = () => {
  const { login } = useAuth();
  const [isLoading, setIsLoading] = useState(false);

  const handleGoogleLogin = useCallback(async (token) => {
    setIsLoading(true);
    const res = await authService.loginGoogle({ id_token: token });
    if (res.ok) {
      await login(res.data);
    }
    setIsLoading(false);
    return res;
  }, [login]);

  const handleGoogleRegistration = useCallback(async (token) => {
    setIsLoading(true);
    const res = await authService.registrationGoogle({ id_token: token });
    if (res.ok) {
      await login(res.data, { isRegistration: true });
    }
    setIsLoading(false);
    return res;
  }, [login]);

  return { handleGoogleLogin, handleGoogleRegistration, isLoading };
};
```

## Social Login Component

```typescript
const SocialLogin = ({ mode = 'login' }) => {
  const { handleGoogleLogin, handleGoogleRegistration, isLoading } = useGoogleAuth();

  const handlePress = async () => {
    const token = await getGoogleToken(); // Platform-specific OAuth
    if (mode === 'login') {
      await handleGoogleLogin(token);
    } else {
      await handleGoogleRegistration(token);
    }
  };

  return (
    <GradientButton
      title="Continue with Google"
      onPress={handlePress}
      loading={isLoading}
    />
  );
};
```

## Related Documents

- [Auth Flow Overview](./01-auth-flow-overview.md)
- [Phone OTP Authentication](./02-phone-otp-authentication.md)
