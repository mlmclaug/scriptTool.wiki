# Loading Common Utility/Helper Classes #

A class can be loaded from a file external to your script.
Note: this is in addition to the usual java include statments.

The syntax is 

	myClass = serviceFactory(filename)

serviceFactory instantiates an instance of a class and adds a 'script' property. 
The script property makes all the script properties and methods available for use 
in to the service class.  The service class can now call:  script.sql ... script.username  etc... 


Simple Utility Example (sfsUtilities.groovy):

	import groovy.sql.Sql;
	class sfsUtilities{

	    Integer active_sprhold(Integer input_pidm,String input_code,String input_date){
	    	// Returns the count of a particular hold active on a given student 
	        String s ='''select count(sprhold_pidm) numholds from sprhold
	           where sprhold_pidm = :input_pidm and sprhold_hldd_code = :input_code 
	           	and :input_date < to_char(sprhold_to_date,'YYYYMMDD')'''

	        return script.sql.firstRow(s, 
	                [input_pidm:input_pidm,input_code:input_code,input_date:input_date]).numholds
	    }   

	    List aidy_to_term(String input_aidy){
	    	// Returns list of [fall,spring,summer] term codes for aidy
	        String q = '''select
	        UVM_UTILS.ACADYR_TERM(:aidy, 'Fall')   fallt
	        ,UVM_UTILS.ACADYR_TERM(:aidy, 'Spring') sprt 
	        ,UVM_UTILS.ACADYR_TERM(:aidy, 'Summer') sumt
	        from dual'''

	        Sql sql = script.sql
	        def r = sql.firstRow(q, [aidy:input_aidy])
	        return [r.fallt, r.sprt, r.sumt]
	    }   
	}
