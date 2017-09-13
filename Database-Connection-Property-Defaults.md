# Database Connection Property Defaults #

The program's database property defaults are as follows:

	database.env_dbname='ORACLE_SID'
	database.dflt_dbname='ORCL'
	database.url='jdbc:oracle:thin:@localhost:1521:ORCL' 
	database.driver_name = 'oracle.jdbc.OracleDriver'

All these properties can be over written in the scripttool-config.groovy file(s). See [Setting Property Defaults](https://github.com/mlmclaug/scriptTool/wiki/Setting-Property-Defaults).

In addition, the environment variable JDBC_CONNECTION can be used to set the default database url. The environment variable JDBC_DRIVER can be used to overwrite the default database driver name.

Any information provided via the commandline {dbc} takes presidence over the defaults.