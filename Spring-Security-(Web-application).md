## Summary

The framework will use the specified `AuthenticationServiceProvider`, typically a custom class implementing that interface.

This interface only defines two methods.

* `boolean supports(Class<?> authentication)` returns true if the class might support the specified authentication object.
* `Authentication authenticate(Authentication authentication) throws AuthenticationException` performs the authentication. It may return null, meaning that another `AuthenticationServiceProvider` should be tried.

The `Authentication` object is a holder of the credentials and Authorities (permissions), with a flag indicating whether the principal has been authenticated or not yet.

The framework provides some interfaces that may be used by standardized implementations of `AuthenticationServiceProvider` and in any case are good to use in a custom implementation.

The `UserDetailsService` implements a single method

* `UserDetails loadUserByUsername(String username) throws UsernameNotFoundException`

The `UserDetails` object is a placeholder for username, password and authorities and includes methods to signal whether the user is blocked for different reasons.

The `PasswordEncoder` interface defines methods for checking and encoding a password, and the framework provides some reference implementations.

## Implementation









