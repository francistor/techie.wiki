Custom filters may be added or used to replace default ones in Spring Security.

In the following example, a filter for the `/login` endpoint validates the `username/password` or the `username/code` in the header (as part of a two factor authentication scheme) and generates an access token, and another one validates the token with JWT format.

Filter for the `/login` endpoint

```java
@Component
public class LoginAuthenticationFilter extends OncePerRequestFilter{

    @Autowired
    private UsernamePasswordAuthenticationProvider usernamePasswordAuthenticationProvider;

    @Autowired
    private OtpAuthenticationProvider otpAuthenticationProvider;

    @Value("${jwt.signing.key}")
    private String signingKey;

    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain)
            throws ServletException, IOException {

            // Build the authentication object from the request
            // The same /login path us used for login/password and login/code
            // We build the appropriate type of Authentication object depending on the request

            String username = request.getHeader("username");
            String password = request.getHeader("password");
            String code = request.getHeader("code");

            // Exception is thrown if could not authenticate
            if(code == null && username != null && password != null){
                // using login and password, and authenticate
                UsernamePasswordAuthentication authentication = new UsernamePasswordAuthentication(username, password);

                // This will call UsernamePasswordAuthenticationProvider
                usernamePasswordAuthenticationProvider.authenticate(authentication);
            } else if (username != null && code != null) {
                // use login and code, and check
                OtpAuthentication authentication = new OtpAuthentication(username, code);

                // This will call OtpAuthenticationProvider
                otpAuthenticationProvider.authenticate(authentication);

                // Create jwt token and set in the response
                SecretKey key = Keys.hmacShaKeyFor(signingKey.getBytes(StandardCharsets.UTF_8));
                String jwt = Jwts.builder().claim("username", username).signWith(key).compact();

                response.setHeader("authorization", jwt);
            } else {
                response.setStatus(403);
            }

            // Does not call the filter chain
    }

    @Override
    protected boolean shouldNotFilter(HttpServletRequest request){
        return !request.getServletPath().equals("/login");
    }
}
```

Filter for validating the token (all other endpoints)

```java
@Component
public class JwtAuthenticationFilter extends OncePerRequestFilter{

    @Value("${jwt.signing.key}")
    private String signingKey;

    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain)
            throws ServletException, IOException {

            String token = request.getHeader("authorization");

            // Validate the token
            SecretKey key = Keys.hmacShaKeyFor(signingKey.getBytes(StandardCharsets.UTF_8));
            Claims claims = Jwts.parserBuilder().setSigningKey(key).build().parseClaimsJws(token).getBody();
            String username = String.valueOf(claims.get("username"));

            if(username == null){
                // Bad token
                response.sendError(HttpStatus.UNAUTHORIZED.value());
                return;
            }

            // Create authentication and set in the context
            SecurityContextHolder.getContext().setAuthentication(new UsernamePasswordAuthentication(username, null, List.of(new SimpleGrantedAuthority("user"))));

            // Process the request
            filterChain.doFilter(request, response);
    }

    @Override
    protected boolean shouldNotFilter(HttpServletRequest request){
        return request.getServletPath().equals("/login");
    }
    
}
```

In the above examples, custom authentication providers are used directly, instead of invoking an authentication manager. In reality, not even this part of Spring security needs to be used. Any piece of code that performs the authentication and throws a `BadCredentialsException` if necessary would do the trick.

The only important part is, when the user is authenticated, an authentication object must be stored in the `SecurityContextHolder`. The lines below are the relevant ones

```java
// Create authentication and set in the context
SecurityContextHolder.getContext().setAuthentication(new OtpPasswordAuthentication(username, null, List.of(new SimpleGrantedAuthority("user"))));
```

The custom `Authentication` object is like this

```java
public class OtpAuthentication extends UsernamePasswordAuthenticationToken {

    public OtpAuthentication(Object principal, Object credentials) {
        super(principal, credentials);
    }

    public OtpAuthentication(Object principal, Object credentials, Collection<? extends GrantedAuthority> authorities) {
        super(principal, credentials, authorities);
    }   
}
```

### Configuration

If we had really used the AuthenticationProviders and the AuthenticationManager, we should have registered them in the filterChain method, with

```java
http.authenticationProvider(usernamePasswordAuthenticationProvider).authenticationProvider(otpAuthenticationProvider);
```

The relevants parte of the configuration are the registration of the filters in the appropriate positions and force authorization of all requests.

```java
@Configuration
public class SecurityConfig {

    @Autowired
    UsernamePasswordAuthenticationProvider usernamePasswordAuthenticationProvider;

    @Autowired
    OtpAuthenticationProvider otpAuthenticationProvider;

    @Autowired
    LoginAuthenticationFilter loginAuthenticationFilter;

    @Autowired
    JwtAuthenticationFilter jwtAuthenticationFilter;
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {

        // Register both authentication providers: shown above but not necessary here

        // Disable crsf
        http.csrf(c -> c.disable());

        http.addFilterAt(loginAuthenticationFilter, BasicAuthenticationFilter.class);

        http.addFilterAfter(jwtAuthenticationFilter, LoginAuthenticationFilter.class);

        // Authenticate all requests
        http.authorizeHttpRequests((authz) -> authz.anyRequest().authenticated());

        return http.build();
    }
```

