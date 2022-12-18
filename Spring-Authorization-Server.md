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

## Code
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

