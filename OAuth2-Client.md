In this page we'll show the basics of authenticating clients in a web application using OAuth2 against github.

## Setup a Github client application

Go to Github --> Settings --> Developer Settings --> OAuth Apps --> New OAuth app

The client_id and client_secret will be needed to configure in the web application. Also, the Authorization Callback URL, that needs to match what will be sent by the client application.

## Code in the application

Using an external identity server may be configured using the properties of the application. Here we are showing the hard way.

Configure http security to use `auth2Login`, and create a `ClientRegistrationRepository` bean, for instance of type InMemory, holding an instance of a `ClientRegistration` with the appropriate parameters. The `.redirectURI` method must have as parameters the string shown in the code `"{baseUrl}/{action}/oauth2/code/{registrationId}"`

```java
@Configuration
public class AppConfiguration {

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {

        http.oauth2Login(c -> {});

        // Authenticate all requests
        http.authorizeHttpRequests((authz) -> authz.anyRequest().authenticated());

        return http.build();
    }


    public ClientRegistration clientRegistration(){
        return ClientRegistration.
            withRegistrationId("github").
            clientId("05a50bb9e5b17f0a55c7").
            clientSecret("6a2c2f7fd6255de643e46eb2b133197d05d3d0cf").
            scope(new String[]{"read:user"}).
            authorizationUri("https://github.com/login/oauth/authorize").
            tokenUri("https://github.com/login/oauth/access_token").
            userInfoUri("https://api.github.com/user").
            userNameAttributeName("id").
            clientName("GitHub").
            authorizationGrantType(AuthorizationGrantType.AUTHORIZATION_CODE).
            redirectUri("{baseUrl}/{action}/oauth2/code/{registrationId}").
        build();
    }

    @Bean
    public ClientRegistrationRepository clientRegistrationRepository(){
        return new InMemoryClientRegistrationRepository(clientRegistration());
    }
}
```

