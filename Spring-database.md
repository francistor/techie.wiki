## Spring database

### Dependencies

Add a dependency for Spring jdbc

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-jdbc</artifactId>
</dependency>
```

And for the database to use. In the examples that follow, h2 is used.

```xml
<dependency>
  <groupId>com.h2database</groupId>
  <artifactId>h2</artifactId>
  <scope>runtime</scope>
</dependency>
```

### Configuration

The database access properties are configured in `application.properties`. This is useful if there is only one database. Otherwise a specific Datsource must be used (see later). The following example is for h2

```properties
spring.datasource.url=jdbc:h2:mem:psba
spring.datasource.username=api_user
spring.datasource.password=mypassword
spring.sql.init.mode=always
spring.h2.console.enabled=true
```

Upon initialization of the application, the .sql in `resources/schema.sql` is executed automatically. Since the data in h2 configured as in memory database disappears after each initializtion, `spring.sql.init.mode=always` is appropriate.

The example above shows a property to enable the h2 console, which will be accessible at `http://localhost:8080/h2-console`.

### Model object

For reading, usually a model object is required. A simple placeholder of properties with getter and setter methods.

### Repository object

Usually a @Repository bean is used to embed all data access operations. Typically, this is injected a jdbcTemplate object.

```java
@Repository
public class PSBARepository {

    private static Logger logger = LoggerFactory.getLogger(PSBARepository.class);

    private final JdbcTemplate jdbc;

    public PSBARepository(JdbcTemplate jdbc){
        this.jdbc = jdbc;
    }
```

### Insertion

Just specify the sql and the parameters in the `update` method.

```java
    public void createClient(Client client){
        String sql = "INSERT INTO clients (ExternalClientId, PlanName, BlockingStatus) VALUES (?, ?, ?)";

        jdbc.update(sql, client.getExternalClientId(), client.getPlanName(), client.getBlockingStatus());
    }
```

If an auto-generated id is to be returned, things are a little more complicated. The update method needs to be passed a `PreparedStatementCreator` that is a function receiving a connection, and a `GeneratedKeyHolder`. The PreparedStatement need also Statement.RETURN_GENERATED_KEYS as parameter.

```java
    public int createClientWithId(Client client){
        String sql = "INSERT INTO clients (ExternalClientId, PlanName, BlockingStatus) VALUES (?, ?, ?)";

        KeyHolder keyHolder = new GeneratedKeyHolder();
        int rowsAffected = jdbc.update(conn -> {
            PreparedStatement ps = conn.prepareStatement(sql, Statement.RETURN_GENERATED_KEYS);
            ps.setString(1, client.getExternalClientId());
            ps.setString(2, client.getPlanName());
            ps.setInt(3, client.getBlockingStatus());
            return ps;
        }, keyHolder);

        var key = keyHolder.getKey();
        if(key == null){
            logger.error("key was null " + rowsAffected);
            return 0; 
        } else return key.intValue();
    }
```

### Reading

Unless a very simple thing needs to be done, a RowMapper object is required.

```java
public Optional<Client> findClientById(int clientId){

        String sql = "SELECT ClientId, ExternalClientId, ContractId, PersonalId, SecondaryId, ISP, BillingCycle, PlanName, BlockingStatus, PlanOverride, PlanOverrideExpDateUTC, AddonProfileOverride, AddonProfileOverrideExpDateUTC, CampaignProfile, CampaignExpDateUTC " +
        "FROM clients where ClientId = ?";

        RowMapper<Client> clientRowMapper = (r, i) -> {
            Client client = new Client();

            client.setClientId(r.getInt("ClientId"));
            client.setExternalClientId(r.getString("ExternalClientId"));
            client.setContractId((r.getString("ContractId")));
            client.setPersonalId(r.getString("PersonalId"));
            client.setSecondaryId(r.getString("SecondaryId"));
            client.setISP(r.getString("ISP"));
            client.setBillingCycle(r.getInt("BillingCycle"));
            client.setPlanName(r.getString("PlanName"));
            client.setBlockingStatus(r.getInt("BlockingStatus"));
            client.setPlanOverride(r.getString("PlanOverride"));
            var poed = r.getTimestamp("PlanOverrideExpDateUTC");
            client.setPlanOverrideExpDateUTC(poed == null ? null : poed.toInstant());
            client.setAddonProfileOverride(r.getString("AddonProfileOverride"));
            var aoed = r.getTimestamp("AddonProfileOverrideExpDateUTC");
            client.setAddonProfileOverrideExpDateUTC(aoed == null ? null : aoed.toInstant());
            client.setCampaignProfile(r.getString("CampaignProfile"));
            var ced = r.getTimestamp("CampaignExpDateUTC");
            client.setCampaignExpDateUTC(ced == null ? null : ced.toInstant());

            return client;
        };

        var clientList = jdbc.query(sql, clientRowMapper, clientId); 
        if(clientList.size() == 0) return Optional.empty(); else return Optional.of(clientList.get(0));
    }
```

### Schema used

```sql
CREATE TABLE IF NOT EXISTS clients (
    ClientId INT AUTO_INCREMENT PRIMARY KEY,
    ExternalClientId VARCHAR(64) NOT NULL,
    ContractId VARCHAR(64),
    PersonalId VARCHAR(64),
    SecondaryId VARCHAR(64),
    ISP VARCHAR(32),
    BillingCycle INT,
    PlanName VARCHAR(32) NOT NULL,
    BlockingStatus INT NOT NULL,
    PlanOverride VARCHAR(64),
    PlanOverrideExpDateUTC TIMESTAMP,
    AddonProfileOverride VARCHAR(64),
    AddonProfileOverrideExpDateUTC TIMESTAMP,
    CampaignProfile VARCHAR(64),
    CampaignExpDateUTC TIMESTAMP
);

CREATE UNIQUE INDEX ClientsExternalClientId_idx ON clients (ExternalClientId);
CREATE INDEX ClientsContractId_idx ON clients (ContractId);
CREATE INDEX ClientsPersonalId_idx ON clients (PersonalId);
```



