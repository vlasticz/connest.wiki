### Command line arguments
**setenv.sh**

`export CATALINA_OPTS="$CATALINA_OPTS`

`-Dconnest.config.path=/opt/apache-tomcat-8.0.50/conf/connest.properties`
`-Dconnest.debug=true`

`"`

`echo "Using CATALINA OPTS: $CATALINA_OPTS"`


***
### Properties file
**connest.properties**

`# Tue Mar 13 22:22:03 CET 2018`\
`# Connest properties file`


`# Use either JNDI or JDBC`\
`datasource.type=JNDI`

`# If JNDI is specified as datasource.type, datasource.context must be specified too.`\
`datasource.context=jdbc/connest`

`# If JDBC is specified, uncomment and set up.`\
`# user=connest`\
`# url=jdbc\:mysql\://virt-ocean\:3306/connest`\
`# pass=connest`


***
### JNDI example
**server.xml**\
`<Host>`\
&emsp;`<Context docBase="connest" path="/connest" reloadable="true" source="org.eclipse.jst.jee.server:connest">`\
&emsp;&emsp;`<Resource name="jdbc/connest" auth="Container" type="javax.sql.DataSource"`\
&emsp;&emsp;&emsp;`driverClassName="com.mysql.jdbc.Driver"`\
&emsp;&emsp;&emsp;`username="connest"`\
&emsp;&emsp;&emsp;`password="connest"`\
&emsp;&emsp;&emsp;`url="jdbc:mysql://virt-ocean:3306/connest"`\
&emsp;&emsp;&emsp;`maxTotal="2"`\
&emsp;&emsp;&emsp;`maxIdle="0"`\
&emsp;&emsp;&emsp;`maxWaitMillis="30000"`\
&emsp;&emsp;`/>  `\
&emsp;`</Context>`\
`</Host>`