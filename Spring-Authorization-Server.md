The Spring Authorization Server projects allows building an OAuth2 authorization server highly customizable very easily.

In `https://docs.spring.io/spring-authorization-server/docs/current/reference/html/getting-started.html` there is a getting started guide to setup an authorization server quickly. The code has some limitations, though: the client repository, authorization service and consent service use all an in memory implementation, which obviously is not suitable for a production environment. Also, the UserDetails service is in memory but, what is worse, if the User object is customized in any way, serialization stops working and we get an error. This is probably a bug, but here a workaround is presented.

## Creating the project
Use Spring initializer with Spring Security, Spring Web, and JDBC Data as dependencies. The Authorization server dependency needs to be added manually

```xml
<dependency>
  <groupId>org.springframework.security</groupId>
  <artifactId>spring-security-oauth2-authorization-server</artifactId>
  <version>1.0.0</version>
</dependency>
```

Here we'll use the embedded h2 database.

## Database
We'll replace the in-memory implementations with Jdbc implementations for
* RegisteredClientRepository
* OAuth2AuthorizationService
* OAuth2AuthorizationConsentService

Those need some tables in the database, with specifc schemas. The documentation is java resources inside the Authorization Server jar file. In order to print them we can use the following lines of code in the `main` application method. 

```java
var resource = new ClassPathResource("org/springframework/security/oauth2/server/authorization/client/oauth2-registered-client-schema.sql");
System.out.println(new String(resource.getInputStream().readAllBytes()));

resource = new ClassPathResource("org/springframework/security/oauth2/server/authorization/oauth2-authorization-consent-schema.sql");
System.out.println(new String(resource.getInputStream().readAllBytes()));

resource = new ClassPathResource("org/springframework/security/oauth2/server/authorization/oauth2-authorization-schema.sql");
System.out.println(new String(resource.getInputStream().readAllBytes()));

SpringApplication.run(AuthserverApplication.class, args);
```

That boils down to using this schema.sql file. Notice that we are using also a specific `Users` table. The other three are the ones specific for the Authorization server.

```sql
create table if not exists Users (
    id identity,
    username varchar(64),
    password varchar(64),
    fullname varchar(64)
);

CREATE TABLE if not exists oauth2_registered_client (
    id varchar(100) NOT NULL,
    client_id varchar(100) NOT NULL,
    client_id_issued_at timestamp DEFAULT CURRENT_TIMESTAMP NOT NULL,
    client_secret varchar(200) DEFAULT NULL,
    client_secret_expires_at timestamp DEFAULT NULL,
    client_name varchar(200) NOT NULL,
    client_authentication_methods varchar(1000) NOT NULL,
    authorization_grant_types varchar(1000) NOT NULL,
    redirect_uris varchar(1000) DEFAULT NULL,
    scopes varchar(1000) NOT NULL,
    client_settings varchar(2000) NOT NULL,
    token_settings varchar(2000) NOT NULL,
    PRIMARY KEY (id)
);

CREATE TABLE oauth2_authorization_consent (
    registered_client_id varchar(100) NOT NULL,
    principal_name varchar(200) NOT NULL,
    authorities varchar(1000) NOT NULL,
    PRIMARY KEY (registered_client_id, principal_name)
);

CREATE TABLE oauth2_authorization (
    id varchar(100) NOT NULL,
    registered_client_id varchar(100) NOT NULL,
    principal_name varchar(200) NOT NULL,
    authorization_grant_type varchar(100) NOT NULL,
    authorized_scopes varchar(1000) DEFAULT NULL,
    attributes blob DEFAULT NULL,
    state varchar(500) DEFAULT NULL,
    authorization_code_value blob DEFAULT NULL,
    authorization_code_issued_at timestamp DEFAULT NULL,
    authorization_code_expires_at timestamp DEFAULT NULL,
    authorization_code_metadata blob DEFAULT NULL,
    access_token_value blob DEFAULT NULL,
    access_token_issued_at timestamp DEFAULT NULL,
    access_token_expires_at timestamp DEFAULT NULL,
    access_token_metadata blob DEFAULT NULL,
    access_token_type varchar(100) DEFAULT NULL,
    access_token_scopes varchar(1000) DEFAULT NULL,
    oidc_id_token_value blob DEFAULT NULL,
    oidc_id_token_issued_at timestamp DEFAULT NULL,
    oidc_id_token_expires_at timestamp DEFAULT NULL,
    oidc_id_token_metadata blob DEFAULT NULL,
    refresh_token_value blob DEFAULT NULL,
    refresh_token_issued_at timestamp DEFAULT NULL,
    refresh_token_expires_at timestamp DEFAULT NULL,
    refresh_token_metadata blob DEFAULT NULL,
    PRIMARY KEY (id)
);
```

## Boilerplate code

The following configuration, to be set in the configuration class, is boilerplate.

```java
@Bean
@Order(1)
public SecurityFilterChain authServerSecurityFilterChain(HttpSecurity http) throws Exception {
	OAuth2AuthorizationServerConfiguration.applyDefaultSecurity(http);
	http.getConfigurer(OAuth2AuthorizationServerConfigurer.class).oidc(Customizer.withDefaults());
	http.exceptionHandling((exceptions) -> 
		exceptions.authenticationEntryPoint(new LoginUrlAuthenticationEntryPoint("/login"))
	). 
	// Accept access tokens for User Info and/or Client Registration
	oauth2ResourceServer(OAuth2ResourceServerConfigurer::jwt); 

	return http.build();
}

@Bean 
public AuthorizationServerSettings authorizationServerSettings() {
	return AuthorizationServerSettings.builder().build();
}
```

The security configuration for the "standard" web pages is also boilerplate

```java
@Bean
@Order(2)
public SecurityFilterChain defaultSecurityFilterChain(HttpSecurity http) throws Exception{
    http.authorizeHttpRequests(
        (authorize) -> authorize.requestMatchers("/h2-console").permitAll().anyRequest().authenticated()
    ).formLogin(Customizer.withDefaults());

    // Only for h2-console
    http.csrf().disable();
    http.headers().frameOptions().disable();

    return http.build();
}
```

## RegisteredClientsRepository

Making use of a JDBC Clients repository

```java
@Bean 
public RegisteredClientRepository registeredClientRepository(JdbcTemplate jdbcTemplate) {
	var clientRepo = new JdbcRegisteredClientRepository(jdbcTemplate);
	return clientRepo;
}
```

Which requires one client created in the database

```sql
insert into oauth2_registered_client (
    id, 
    client_id, 
    client_id_issued_at, 
    client_secret, 
    client_secret_expires_at,
    client_name,
    client_authentication_methods,
    authorization_grant_types,
    redirect_uris,
    scopes,
    client_settings,
    token_settings) 
    
    values (
    'a5e1d365-ff1b-4796-8b6f-e962b7aac483',
    'myclient',
    CURRENT_TIMESTAMP(),
    '{noop}secret',
    NULL,
    'a5e1d365-ff1b-4796-8b6f-e962b7aac483',
    'client_secret_basic',
    'refresh_token,client_credentials,authorization_code',
    'http://127.0.0.1:9090/login/oauth2/code/taco-admin-client',
    'WriteScope,ReadScope,openid,profile',
    '{"@class":"java.util.Collections$UnmodifiableMap","settings.client.require-proof-key":false,"settings.client.require-authorization-consent":true}',
    '{"@class":"java.util.Collections$UnmodifiableMap","settings.token.reuse-refresh-tokens":true,"settings.token.id-token-signature-algorithm":["org.springframework.security.oauth2.jose.jws.SignatureAlgorithm","RS256"],"settings.token.access-token-time-to-live":["java.time.Duration",300.000000000],"settings.token.access-token-format":{"@class":"org.springframework.security.oauth2.server.authorization.settings.OAuth2TokenFormat","value":"self-contained"},"settings.token.refresh-token-time-to-live":["java.time.Duration",3600.000000000],"settings.token.authorization-code-time-to-live":["java.time.Duration",300.000000000]}'
    );
```

The redirecturis are comma separated, and need to be the same as the client will send. The client settings and token settings where reverse engineered by creating a RegisteredClient and saving it, using the following code

```java

RegisteredClient registeredClient = RegisteredClient.withId(UUID.randomUUID().toString())
	.clientId("myclient")
	.clientSecret("{noop}secret")
	.clientAuthenticationMethod(ClientAuthenticationMethod.CLIENT_SECRET_BASIC)
	.authorizationGrantType(AuthorizationGrantType.AUTHORIZATION_CODE)
	.authorizationGrantType(AuthorizationGrantType.REFRESH_TOKEN)
	.authorizationGrantType(AuthorizationGrantType.CLIENT_CREDENTIALS)
	.redirectUri("http://127.0.0.1:9090/login/oauth2/code/taco-admin-client")
	.scope(OidcScopes.OPENID)
	.scope(OidcScopes.PROFILE)
	.scope("ReadScope")
	.scope("WriteScope")
	.clientSettings(ClientSettings.builder().requireAuthorizationConsent(true).build())
	.build();
		

var clientRepo = new JdbcRegisteredClientRepository(jdbcTemplate);
clientRepo.save(registeredClient);
```

The scopes requested must also be declared here, or the authorization process will fail.

## Customizing the user

In the example in the website, a standard User is returned by an in-memory UserDetailsService. If the User is customized, for example adding a new attribute such as fullname, the process fails with a serialization exception. As a workaround, a Jackson Mixin class needs to be created for our specialized user, and used later. For instance, the User class is as follows

```java
import lombok.Data;

@Data
public class User implements UserDetails{

    private long id;
    private String username;
    private String password;
    private String fullname;

    public User(long id, String username, String password, String fullname){
        this.id = id;
        this.username = username;
        this.password = password;
        this.fullname = fullname;
    }

    @Override
    public Collection<? extends GrantedAuthority> getAuthorities() {
        return Arrays.asList();
    }

    @Override
    public String getPassword() {
        return password;
    }

    @Override
    public String getUsername() {
        return username;
    }

    @Override
    public boolean isAccountNonExpired() {
        return true;
    }

    @Override
    public boolean isAccountNonLocked() {
        return true;
    }

    @Override
    public boolean isCredentialsNonExpired() {
        return true;
    }

    @Override
    public boolean isEnabled() {
        return true;
    }
}
```

Which requires a Mixin class like this

```java
@JsonTypeInfo(use = JsonTypeInfo.Id.CLASS)
@JsonAutoDetect(fieldVisibility = JsonAutoDetect.Visibility.ANY, getterVisibility = JsonAutoDetect.Visibility.NONE,
      isGetterVisibility = JsonAutoDetect.Visibility.NONE)
@JsonIgnoreProperties(ignoreUnknown = true)
public class UserMixin {

   @JsonCreator
   public UserMixin(@JsonProperty("id") long id, @JsonProperty("username") String username, @JsonProperty("password") String password, @JsonProperty("fullname") String fullname) {}

}

```

## OAuth2AuthorizationService

In principle, this should be a matter of creating a JdbcOAuth2AuthorizationService, but here we need to declare the Mixin for the User class.

```java
@Bean
public OAuth2AuthorizationService authorizationService(JdbcTemplate jdbcTemplate, RegisteredClientRepository clientRepo) {
	var service = new JdbcOAuth2AuthorizationService(jdbcTemplate, clientRepo);

	// Due to the problem with user serialization, we have to do all this
	JdbcOAuth2AuthorizationService.OAuth2AuthorizationRowMapper rowMapper = new JdbcOAuth2AuthorizationService.OAuth2AuthorizationRowMapper(clientRepo);
	ObjectMapper objectMapper = new ObjectMapper();
	ClassLoader classLoader = JdbcOAuth2AuthorizationService.class.getClassLoader();
	List<com.fasterxml.jackson.databind.Module> securityModules = SecurityJackson2Modules.getModules(classLoader);
	objectMapper.registerModules(securityModules);
	objectMapper.registerModule(new OAuth2AuthorizationServerJackson2Module());
	// Use here the Mixin class
	objectMapper.addMixIn(User.class, UserMixin.class);
	rowMapper.setObjectMapper(objectMapper);
	service.setAuthorizationRowMapper(rowMapper);

	return service;
}
```

## OAuth2AuthorizationConsentService

Only creating it as a Jdbc type is required

```java
@Bean
public OAuth2AuthorizationConsentService authorizationConsentService(JdbcTemplate jdbcTemplate, RegisteredClientRepository clientRepo) {
	return new JdbcOAuth2AuthorizationConsentService(jdbcTemplate, clientRepo);
}
```

## Testing

Invoke the following URL

`http://localhost:9000/oauth2/authorize?response_type=code&client_id=myclient&redirect_uri=http://127.0.0.1:9090/login/oauth2/code/taco-admin-client&scope=ReadScope+WriteScope`

In the redirected URL, take the `code` parameter

```bash
code=B-Ep6qPy0WV6Ap8s0caGaWRjxMUG2nwJY5wl9fZ3-f3M6vHEeXsdHaspnekBAEWsxSJjIaOegPCPYadhuec5RWwz_kkbVlOC1ru2-3oHNIhyu09IofT2QnkMPcyn3Edg
```

And then invoke the URL that the client will finally use to get the autorization token

```bash
curl localhost:9000/oauth2/token \
-H"Content-type: application/x-www-form-urlencoded" \
-d"grant_type=authorization_code" \
-d"redirect_uri=http://127.0.0.1:9090/login/oauth2/code/taco-admin-client" \
-d"code=$code" \
-u myclient:secret
```





