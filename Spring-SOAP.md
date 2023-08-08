## Creating a SOAP server with Spring Boot and WSDL first

### Basics

Create a Spring Boot application with only `spring-boot-starter-web-services` as dependency

Store the WSDL under `resources/wsdl`

Here is the WSDL file used as example

```xml
<?xml version="1.0" encoding="UTF-8"?>
<wsdl:definitions name="CCS" targetNamespace="http://CCS/"
	xmlns:wsdl="http://schemas.xmlsoap.org/wsdl/" xmlns:tns="http://CCS/"
	xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:tnsfaults="http://CCS/PSAFaults"
	xmlns:soap="http://schemas.xmlsoap.org/wsdl/soap/">
	<wsdl:types>
		<xsd:schema targetNamespace="http://CCS/">
			<xsd:simpleType name="IP">
				<xsd:restriction base="xsd:string">
					<xsd:whiteSpace value="collapse" />
					<!--<xsd:minLength
					value="7"/>
					<xsd:maxLength value="15"/>
					<xsd:pattern
					value="(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\.(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\.(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\.(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)">
					</xsd:pattern> -->
				</xsd:restriction>
			</xsd:simpleType>

			<xsd:element name="GetConnRecordByIpDate">
				<xsd:complexType>
					<xsd:sequence>
						<xsd:element maxOccurs="1" minOccurs="1" name="ip" type="tns:IP" />
						<xsd:element maxOccurs="1" minOccurs="0" name="numReg" type="xsd:int">
						</xsd:element>
						<xsd:element maxOccurs="1" minOccurs="1" name="startDate"
							type="xsd:dateTime">
						</xsd:element>
						<xsd:element maxOccurs="1" minOccurs="0" name="endDate" type="xsd:dateTime">
						</xsd:element>
					</xsd:sequence>
				</xsd:complexType>
			</xsd:element>
			<xsd:element name="GetConnRecordByIpDateResponse">
				<xsd:complexType>
					<xsd:sequence>
						<xsd:element maxOccurs="1" minOccurs="1" name="sessionRecords"
							type="tns:SessionList" />
					</xsd:sequence>
				</xsd:complexType>
			</xsd:element>
			
			<xsd:complexType name="Session">
				<xsd:sequence>
					<xsd:element maxOccurs="1" minOccurs="1" name="state" type="xsd:string">
					</xsd:element>
					<xsd:element maxOccurs="1" minOccurs="1" name="phone" type="xsd:string">
					</xsd:element>
					<xsd:element maxOccurs="1" minOccurs="1" name="userName" type="xsd:string">
					</xsd:element>
					<xsd:element maxOccurs="1" minOccurs="1" name="sessStart" type="xsd:string">
					</xsd:element>
					<xsd:element maxOccurs="1" minOccurs="0" name="sessEnd" type="xsd:string">
					</xsd:element>
					<xsd:element maxOccurs="1" minOccurs="1" name="nasPort" type="xsd:long">
					</xsd:element>
					<xsd:element maxOccurs="1" minOccurs="1" name="nasIp" type="tns:IP">
					</xsd:element>
					<xsd:element maxOccurs="1" minOccurs="1" name="userIpAddress" type="tns:IP">
					</xsd:element>
					<xsd:element maxOccurs="1" minOccurs="1" name="delIpv6Prefix" type="tns:IP">
					</xsd:element>
					<xsd:element maxOccurs="1" minOccurs="1" name="connInfo" type="xsd:string">
					</xsd:element>
					<xsd:element maxOccurs="1" minOccurs="0" name="terminationCause"
						type="xsd:string" />
				</xsd:sequence>
			</xsd:complexType>

			<xsd:complexType name="SessionList">
				<xsd:sequence>
					<xsd:element maxOccurs="unbounded" minOccurs="0" name="session"
						type="tns:Session">
					</xsd:element>
				</xsd:sequence>
			</xsd:complexType>

		</xsd:schema>
		<xsd:schema targetNamespace="http://CCS/PSAFaults"
			xmlns:xsd="http://www.w3.org/2001/XMLSchema">
			<xsd:element name="GetConnRecordByIpDate_fault">
				<xsd:complexType>
					<xsd:sequence>
						<xsd:element name="GetConnRecordByIpDate_fault" type="xsd:string">
						</xsd:element>
					</xsd:sequence>
				</xsd:complexType>
			</xsd:element>

		</xsd:schema>
	</wsdl:types>

	<wsdl:message name="GetConnRecordByIpDateResponse">
		<wsdl:part name="parameters" element="tns:GetConnRecordByIpDateResponse">
		</wsdl:part>
	</wsdl:message>
	<wsdl:message name="GetConnRecordByIpDateRequest">
		<wsdl:part name="parameters" element="tns:GetConnRecordByIpDate">
		</wsdl:part>
	</wsdl:message>


	<!-- Abstract set of operations -->
	<wsdl:portType name="CCS">
		<wsdl:operation name="getConnRecordByIpDate">
			<wsdl:input message="tns:GetConnRecordByIpDateRequest">
			</wsdl:input>
			<wsdl:output message="tns:GetConnRecordByIpDateResponse">
			</wsdl:output>
			<wsdl:fault name="fault" message="tns:GetConnRecordByIpDate_faultMsg">
			</wsdl:fault>
		</wsdl:operation>
	</wsdl:portType>

	<!-- Defines the protocol and the port to use -->
	<wsdl:binding name="CCSSOAP" type="tns:CCS">
		<soap:binding style="document"
			transport="http://schemas.xmlsoap.org/soap/http" />

		<wsdl:operation name="getConnRecordByIpDate">
			<soap:operation soapAction="http://CCS/getConnRecordByIpDate" />
			<wsdl:input>
				<soap:body use="literal" />
			</wsdl:input>
			<wsdl:output>
				<soap:body use="literal" />
			</wsdl:output>
			<wsdl:fault name="fault">
				<soap:fault use="literal" name="fault" />
			</wsdl:fault>
		</wsdl:operation>
	</wsdl:binding>

	<wsdl:service name="CCS">
		<wsdl:port name="CCSSOAP" binding="tns:CCSSOAP">
			<soap:address location="http://localhost:8080/HPI/services/CCS" />
		</wsdl:port>
	</wsdl:service>

</wsdl:definitions>
```

### Maven plugins for code generation

Use this as plugin dependencies

```xml
<build>
	<plugins>
		<plugin>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-maven-plugin</artifactId>
		</plugin>

		<plugin>
			<groupId>org.jvnet.jaxb2.maven2</groupId>
			<artifactId>maven-jaxb2-plugin</artifactId>
			<version>0.15.2</version>
			<executions>
				<execution>
					<goals>
						<goal>generate</goal>
					</goals>
				</execution>
			</executions>
			<configuration>
				<schemaDirectory>${project.basedir}/src/main/resources/wsdl</schemaDirectory>
				<schemaIncludes>
					<include>*.wsdl</include>
				</schemaIncludes>
			</configuration>
		</plugin>

	</plugins>
</build>
```

An additional dependency is needed for this plugin to work

```xml
<!-- To avoid package javax.xml.bind.annotation does not exist -->
<dependency>
   <groupId>javax.xml.bind</groupId>
   <artifactId>jaxb-api</artifactId>
   <version>2.3.0</version>
</dependency>
```

The generated classes are located under `target/generated-sources`

### Code the endpoints

```java
@Endpoint
public class Endpoints {

    @PayloadRoot(namespace = "http://CCS/", localPart = "GetConnRecordByIpDate")
    @ResponsePayload
    public GetConnRecordByIpDateResponse getConnRecordByIp(@RequestPayload GetConnRecordByIpDate request){

        System.out.println(request);

        GetConnRecordByIpDateResponse response = new GetConnRecordByIpDateResponse();

        return response;
    }
    
}
```

### Tweak the configuration class

```java
@EnableWs
@Configuration
public class WebServiceConfig extends WsConfigurerAdapter{

    @Bean
    public ServletRegistrationBean<MessageDispatcherServlet> messageDispatcherServlet(ApplicationContext applicationContext) {
      MessageDispatcherServlet servlet = new MessageDispatcherServlet();
      servlet.setApplicationContext(applicationContext);
      servlet.setTransformWsdlLocations(true);
      return new ServletRegistrationBean<>(servlet, "/ws/*");
   }

    // WSDL will be available in http://localhost:8080/ws/css.wsdl
    @Bean(name = "css")
    public SimpleWsdl11Definition defaultWsdl11Definition() {
       SimpleWsdl11Definition wsdl11Definition = new SimpleWsdl11Definition();
       wsdl11Definition.setWsdl(new ClassPathResource("/wsdl/css.wsdl"));
       return wsdl11Definition;
    }
}

```

