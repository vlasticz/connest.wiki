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
		`<Resource name="jdbc/connest" auth="Container" type="javax.sql.DataSource"`\
			`driverClassName="com.mysql.jdbc.Driver"`\
			`username="connest"`\
			`password="connest"`\
			`url="jdbc:mysql://virt-ocean:3306/connest"`\
			`maxTotal="2"`\
			`maxIdle="0"`\
			`maxWaitMillis="30000"`\
		`/>  `\
	`</Context>`\
`</Host>`