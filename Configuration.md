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
`# Connest properties file`\


`# Use either JNDI or JDBC`\
`datasource.type=JNDI`\

`# If JNDI is specified as datasource.type, datasource.context must be specified too.`\
`datasource.context=jdbc/connest`\

`# If JDBC is specified, uncomment and set up.`\
`#user=connest`\
`#url=jdbc\:mysql\://virt-ocean\:3306/connest`\
`#pass=connest`