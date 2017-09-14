# Running Your Scripts #

To use scriptTool, simply add the following 2 lines to the top of your script:

	import edu.uvm.banner.ScriptTool;
	@groovy.transform.BaseScript ScriptTool scriptTool

and then call your script as follows:

	groovy {yourscript}.groovy dbc {-enableBanner} {-verbose} {-F{xx}} a b c ....
where

dbc = the database connection information such as the following: 
* /, /@prod, joe@aist, 
* or joe@jdbc:oracle:thin:@ldap://ldap.yourhost.com:389/DBNAME, CN=...
* If the userid or password is not supplied, they will be prompted for.
* If dbc = -nodb - no database will be connected to. See deferred db connection below.

-enableBanner = if specified, banner security checking and banner role elevation will be performed.

-F{xx} = Overrides the default path/name of the output report file.
* The default report file is {current directory}/{yourscript}.lis
* if {xx} is a directory path, the report file will be {xx}/{yourscript}.lis
* if {xx} is not a directory, the report file will be {xx}
* if -F and no other information is provided, the report output is sent to STDOUT.

-verbose = Display details about what is happening. Use the dbgShow(msg) in your script to add messages. This method prints msg to stdout if -verbose is enabled.

a  b c = If provided will be used as responses to Input values that would 
                otherwise be prompted for. Resolved in the order that the prompts are issued.  Use "" to accept defaults responses.

### Setting the environment ###

Calling groovy directly assumes that your environment is setup correctly including the java class path. We use a script called g (for lack of a better name) that sets the appropriate environment and then calls the script.  See below.

Here is an example of a simple call to display usage help:

	g -e 'import edu.uvm.banner.ScriptTool;@groovy.transform.BaseScript ScriptTool scriptTool;println showUsage();'  /nolog | less


We use a shell script to make sure the environment is set. Here is an example:


	#!/bin/bash
	# Helper script to run groovy scripts
	# $GROOVY_HOME is set and $GROOVY_HOME/bin is on the $PATH
	# $JAVA_HOME is set and $JAVA_HOME/bin is on the $PATH
	# points to the current oracle OCI library for SEPS/OS Auth
	# points to current oracle JDBC driver
	# points to shared jars $BANUVM_HOME/ar/java/scripttool
	#
	# 06/30/2016 mlm - original version

	# Force JDK8 on the front of path.
	export GROOVY_HOME=/usr/local/share/groovy/current
	export JAVA_HOME=/u01/app/oracle/product/java/jdk8
	export PATH=$GROOVY_HOME/bin:$JAVA_HOME/bin:$PATH

	# using oracle version 12 JDBC...
	export LD_LIBRARY_PATH=/u01/app/oracle/product/12.1.0.2/client64_1/lib
	export OCI=/u01/app/oracle/product/12.1.0.2/client64_1
	export COMMON=/u01/app/commont/scripttool

	groovy -version
	groovy -cp $OCI/jdbc/lib/ojdbc6.jar:$COMMON/*  "$@"

### Deploy ###

The directory where scriptTool is deployed normally contains the following files:

* scripttool.jar
* commons-csv-1.4.jar
* javax.mail.jar

The 'g' shell command is what we us to call the scripts.  It sets the $JAVA_HOME, $GROOVY_HOME,
the location of Oracle Drivers, and sets classpath w/ scripttool and dependencies.
Edit this script to reflect your environment.  We put this script on the $PATH

show_scripttool_usage - assumes g is on the path.

scripttool-config.groovy - this file contails defaults for your site.  Review and edit as needed.






