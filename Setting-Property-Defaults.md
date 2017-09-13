# Setting Property Defaults #

The configuration file scripttool-config.groovy file can be used to set property defaults.

The search sequence is:
1. The directory where the scripttool.jar is loaded from. This is where site specific defaults are set.
1. The users home directory
1. The current directory the script is running in.

The contents of these files are loaded in the order above and merged together.  Below discusses what defaults can be supplied.

### Database Properties ###

Site defaults for database connections.

	// Name of the environment variable containig the default database name
	database.env_dbname='ORACLE_SID'
	// Default DB name to use when not provided already via 
	// the command line, environment or default url
	database.dflt_dbname='MYDB'
	// Default db url to use. 
	database.url='jdbc:oracle:thin:@ldap://server.school.edu:389/MYDB,CN=OracleContext,dc=aa,dc=bb' 
	// jdbc Driver Name to use. 
	database.driver_name = 'oracle.jdbc.OracleDriver'

### Email Properties ###
The following lists the email properties that can be set.

	 email.host='smtp@gmail.com'
	 email.port='25'
	// email.starttls=true
	// email.username
	// email.password
	// email.from
	// email.to
	// email.cc
	// email.bcc
	// email.subject=''
	// email.body=''

### Queries ###

Various queries used within scripttool can be overridden with site specific queries as needed.

	queries{
		//getDBName = "select sys_context('userenv','db_name') from dual"
		//ck.isStudentID='select uvmfrm_utl.get_pidm(?) pidm from dual'
		//ck.isAIDY='select robinst_aidy_code from robinst where robinst_aidy_code = ?'
		//ck.isTermCD='select stvterm_code from stvterm where stvterm_code = ?'
		//tr.studentid2pidm='select uvmfrm_utl.get_pidm(?) pidm from dual'
		//tr.term2aidy='select uvm_utils.acadyr(?) aidy from dual'
		tr.findstudent='select uvmfrm_utl.findStudentBySomeID(?) pidm from dual'
	}

### Check Constraints ###
The config file can be used to override or add new check constraints to be used to validate data.


	constraints{
		dirExists = {dirname ->
			File f = new File(dirname)
			printIfFalse( !dirname || (f.exists() && f.isDirectory()), "*** Directory not found: ${dirname}.") 
		}
	}

### Translate Methods ###

As with check constraints, the utility translate functions can be overridden or new ones added via the configuration file.

	translates{
		lcase = {input ->
			input.toLowerCase()
		}
	}

### Custom Property defaults ###

You can add your own custom properties to be used in your scripts via the configuration file.

	property = config.defaults.mycustomproperty
