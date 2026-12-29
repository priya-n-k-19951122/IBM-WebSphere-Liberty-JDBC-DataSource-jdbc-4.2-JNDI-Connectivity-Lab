# IBM-WebSphere-Liberty-JDBC-DataSource-jdbc-4.2-JNDI-Connectivity-Lab
This repository documents the end-to-end configuration, shared JDBC driver library setup, JAAS authentication alias mapping, connection pooling, and live JNDI validation (jdbc/AppDB) on IBM WebSphere Liberty 26.0.0.11—portable across both Linux and Windows environments.

Live Verification

• Verification Endpoint: http://localhost:9080/dbtest/
• JNDI Binding: jdbc/AppDB
• Database Engine & Driver: Apache Derby Embedded JDBC Driver (10.14.2.0)

Configuration & Architecture Inventory


Component	Configuration & Resource Details
Application Server
	IBM WebSphere Liberty 26.0.0.11 (Web Profile 8, IBM Java SE 8)
Enabled Features
	webProfile-8.0, adminCenter-1.0, jdbc-4.2
Shared Library (<library>)
	JdbcDriverLib → ${shared.resource.dir}/jdbc/*.jar (derby.jar)
Authentication (<authData>)
	DbAuthAlias (Container-managed JAAS authentication alias)
DataSource (<dataSource>)
	AppDataSource (jndiName="jdbc/AppDB", type="javax.sql.ConnectionPoolDataSource")
Connection Pool
	<connectionManager maxPoolSize="20" minPoolSize="2" connectionTimeout="30s" />
Database Target
	Apache Derby Embedded (${server.config.dir}/resources/data/SampleDB)
Validation Web Module
	dbtest.war (index.jsp performing InitialContext().lookup("jdbc/AppDB"))
  
Repository Structure
websphere-liberty-jdbc-datasource/
├── config/
│   └── server.xml                              # Liberty jdbc-4.2, library, authData & dataSource config
├── dbtest-app/
│   └── index.jsp                               # JSP JNDI lookup & DatabaseMetaData verification page
├── images/
│   └── jdbc-datasource-verification.png        # Screenshot of live http://localhost:9080/dbtest/ result
└── README.md                                   # Complete configuration, deployment & troubleshooting guide

Step 1: Stage the JDBC Driver JAR in Shared Resources

Create the shared JDBC driver directory and place the database driver JAR (derby-10.14.2.0.jar renamed to derby.jar) inside <WLP_HOME>/usr/shared/resources/jdbc/:
# Linux
mkdir -p <WLP_HOME>/usr/shared/resources/jdbc
cp derby-10.14.2.0.jar <WLP_HOME>/usr/shared/resources/jdbc/derby.jar

# Windows
mkdir <WLP_HOME>\usr\shared\resources\jdbc
move /Y "%USERPROFILE%\Downloads\derby-10.14.2.0.jar" <WLP_HOME>\usr\shared\resources\jdbc\derby.jar

Step 2: Configure jdbc-4.2, <library>, <authData>, and <dataSource> in server.xml

Update <WLP_HOME>/usr/servers/defaultServer/server.xml with the jdbc-4.2 feature and DataSource definition:
<server description="defaultServer">

    <featureManager>
        <feature>webProfile-8.0</feature>
        <feature>adminCenter-1.0</feature>
        <feature>jdbc-4.2</feature>
    </featureManager>

    <httpEndpoint id="defaultHttpEndpoint"
                  host="*"
                  httpPort="9080"
                  httpsPort="9443" />

    <basicRegistry id="basic" realm="BasicRealm">
        <user name="wasadmin" password="admin123" />
    </basicRegistry>

    <administrator-role>
        <user>wasadmin</user>
    </administrator-role>

    <!-- JDBC Driver Shared Library -->
    <library id="JdbcDriverLib">
        <fileset dir="${shared.resource.dir}/jdbc" includes="*.jar" />
    </library>

    <!-- Database Credentials Alias -->
    <authData id="DbAuthAlias" user="dbuser" password="dbpassword" />

    <!-- JDBC DataSource Definition (JNDI: jdbc/AppDB) -->
    <dataSource id="AppDataSource"
                jndiName="jdbc/AppDB"
                jdbcDriverRef="JdbcDriver"
                containerAuthDataRef="DbAuthAlias"
                type="javax.sql.ConnectionPoolDataSource">
        <jdbcDriver id="JdbcDriver" libraryRef="JdbcDriverLib" />
        <properties.derby.embedded databaseName="${server.config.dir}/resources/data/SampleDB"
                                   createDatabase="create" />
        <connectionManager maxPoolSize="20" minPoolSize="2" connectionTimeout="30s" />
    </dataSource>

    <applicationManager autoExpand="true"/>

</server>

Step 3: Build & Hot-Deploy dbtest.war to Validate JNDI Connectivity

1. Create index.jsp to perform a JNDI lookup for jdbc/AppDB and inspect DatabaseMetaData:
<%@ page import="javax.naming.*, javax.sql.*, java.sql.*" %>
<%
    Connection conn = null;
    try {
        InitialContext ctx = new InitialContext();
        DataSource ds = (DataSource) ctx.lookup("jdbc/AppDB");
        conn = ds.getConnection();
        DatabaseMetaData meta = conn.getMetaData();
        out.println("Connected to: " + meta.getDatabaseProductName() + " " + meta.getDatabaseProductVersion());
    } finally {
        if (conn != null) try { conn.close(); } catch (Exception ignore) {}
    }
%>

Package into dbtest.war and copy it to dropins/ for zero-downtime deployment:
jar -cvf dbtest.war index.jsp
cp dbtest.war <WLP_HOME>/usr/servers/defaultServer/dropins/

1. Open http://localhost:9080/dbtest/ to confirm live pooled database connectivity.


Key Troubleshooting Lessons

• Resolving CWWKN0008E: An object could not be obtained for name jdbc/AppDB: Verify that the JDBC driver JAR inside ${shared.resource.dir}/jdbc/ is a valid binary archive (~3.1 MB for derby-10.14.2.0.jar) and that server.xml includes <feature>jdbc-4.2</feature> alongside <dataSource jndiName="jdbc/AppDB">.
• Java 8 Runtime Compatibility: When running WebSphere Liberty on IBM Java SE 8, use JDBC drivers compiled for Java 8 (derby-10.14.2.0.jar rather than Derby 10.15+, which requires Java 9+).
• Database Portability: Replacing <properties.derby.embedded> with <properties.oracle> (ojdbc8.jar) or <properties.postgresql> (postgresql.jar) switches the backend database without modifying application code or the jdbc/AppDB JNDI name.

