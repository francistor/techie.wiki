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

### User Model class

Used as placeholder for database operations

```java
public class Myuser {

    private Integer id;
    private String username;
    private String password;

    private EncryptionAlgorithm algorithm;
    private List<Authority> authorities;

// Getters and setters
}

```

### User repository object

Interfaces the database

```java
ublic class UserRepository{
    
    private final JdbcTemplate jdbcTemplate;

    public UserRepository(JdbcTemplate template){
        this.jdbcTemplate = template;
    }

    public Optional<Myuser> findMyuserByUsername(String username){

        //First, get the user
        String userSql = "select id, username, password, algorithm from myuser where username=?";

        RowMapper<Myuser> userRowMapper = (r, i) -> {
            Myuser user = new Myuser();

            user.setId(r.getInt("id"));
            user.setUsername(r.getString("username"));
            user.setPassword(r.getString("password"));
            switch(r.getString("algorithm")) {
                case "BCRYPT":
                    user.setAlgorithm(EncryptionAlgorithm.BCRYPT);
                    break;
                case "SCRYPT":
                    user.setAlgorithm(EncryptionAlgorithm.SCRYPT);
                    break;
                default:
            }

            return user;
        };

        var userList = jdbcTemplate.query(userSql, userRowMapper, username);
        if(userList.size() == 0) return Optional.empty();
        var user = userList.get(0);

        // Get authorities
        String authoritiesSql = "select id, name from authority where myuser=?";

        RowMapper<Authority> authoritiesRowMapper = (r, i) -> {
            Authority authority = new Authority();

            authority.setId(r.getInt("id"));
            authority.setName(r.getString("name"));
            
            return authority;
        };

        var authorities = jdbcTemplate.query(authoritiesSql, authoritiesRowMapper, user.getId());
        user.setAuthorities(authorities);

        return Optional.of(user);
    }
}
```

### UserDetails object

Embeds the above User model class, and implements the interface methods, including `getAuthorities()`, where the simple authorities names are converted to fully fledged `Authority` objects.

```java 
public class CustomUserDetails implements UserDetails{

    private final Myuser user;

    public CustomUserDetails(Myuser user){
        this.user = user;
    }

    public Myuser getUser(){
        return user;
    }

    @Override
    public Collection<? extends GrantedAuthority> getAuthorities() {
        user.getAuthorities().stream().map(
            authority -> new SimpleGrantedAuthority(authority.getName())
        ).collect(Collectors.toList());

        return null;
    }
}
```

### UserDetails service

In charge of implementing the `loadUserByUsername` in the `UserDetailsService` interface. Will use the `UserRepository` and will wrap the retrieved User object into a `UserDetails` object.

```java 
public class MyUserDetailsService implements UserDetailsService {

    @Autowired
    private UserRepository userRepository;

    @Override
    public CustomUserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
        Supplier<UsernameNotFoundException> s = () -> new UsernameNotFoundException("User not found");
        Myuser u = userRepository.findMyuserByUsername(username).orElseThrow(s);
        return new CustomUserDetails(u);
    }
}
```

### AuthenticationProvider

Implements that standard interface using the services above.

```java
@Service
public class AuthenticationProviderService implements AuthenticationProvider{

    @Autowired
    private MyUserDetailsService userDetailsService;

    @Autowired
    private SCryptPasswordEncoder sCryptPasswordEncoder;

    @Autowired
    private BCryptPasswordEncoder bCryptPasswordEncoder;

    @Override
    public Authentication authenticate(Authentication authentication) throws AuthenticationException {
        
        String username = authentication.getName();
        String password = authentication.getCredentials().toString();
        
        CustomUserDetails user = userDetailsService.loadUserByUsername(username);
        switch (user.getUser().getAlgorithm()){
            case BCRYPT:
                return checkPassword(user, password, bCryptPasswordEncoder);
            case SCRYPT:
                return checkPassword(user, password, sCryptPasswordEncoder);
        }

        throw new BadCredentialsException("Bad credentials type");
    }

    @Override
    public boolean supports(Class<?> aClass) {
        return UsernamePasswordAuthenticationToken.class.isAssignableFrom(aClass);
    }

    private Authentication checkPassword(CustomUserDetails user, String rawPassword, PasswordEncoder encoder){
        if(encoder.matches(rawPassword, user.getPassword()))
            return new UsernamePasswordAuthenticationToken(
                user.getUsername(), 
                user.getPassword(),
                user.getAuthorities());
        else
            throw new BadCredentialsException("Bad credentials");
    }
    
}

```

### Configuration

The configuration class instantiates the basic beans and configures the authentication. In this case, based on a login form provided by the framework and redirecting to `/main`. Exceptions may be configured in the Bean returning a `WebSecurityCustomizer`.

```java
@Configuration
public class ProjectConfig{

    @Autowired
    private AuthenticationProviderService authenticationProvider;

    @Bean
    public BCryptPasswordEncoder bCryptPasswordEncoder(){
        return new BCryptPasswordEncoder();
    }

    @Bean
    public SCryptPasswordEncoder SCryptPasswordEncoder(){
        return new SCryptPasswordEncoder();
    }

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http.formLogin().defaultSuccessUrl("/main", true);
        http.authorizeRequests().anyRequest().authenticated();
        http.authenticationProvider(authenticationProvider);
        return http.build();
    }

    @Bean
    public WebSecurityCustomizer webSecurityCustomizer(){
        return (web) -> web.ignoring().antMatchers("/**");
    }
}
```










