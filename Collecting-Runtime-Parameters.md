# Collecting Runtime Parameters #

Parameters are supplied on the command line in the order they would be prompted for. If not supplied, they will be prompted for.

Here is an example of using the input method.

	//Collect runtime parameters for term.
	Map parms = [:]
	parms.term = input("Term Code", get_global('CurrTerm'), ck.required, ck.isTermCD)      
	parms.outputfilename = input("FileName", '', ck.required)      


There are three arguments to the input method.  
1. The prompt to be issued.
1. The default value to use if the user simply presses enter. (optional)
1. A list of check constraints to be applied to the input date. (optional)


Check Constraints (the ck property) is a map where each element is a closure which the purpose is to validate some input.
A check constraint looks at the input and returns true if all is ok.  They will return false after having output an error message if the data doesn't pass the test.  That is it.

### Adding Custom Check Constraints ###

You can create your own constraints in your script and use them to validate input.  Shared constraints can be added usng the configuration files or load from external utility classes. 

Simple example of a custom check constraint:

	Closure dirExists = {dirname ->
		File f = new File(dirname)
		printIfFalse( !dirname || (f.exists() && f.isDirectory()), "*** Directory not found: ${dirname}.") 
	}
}

Note: printIfFalse is a convenience method provided by scriptTool.

To call your custom check constraint, simply add it to the list of constraints passed into the input() method.

	parms.sourcedirectory = input("Source Directory", '', ck.required, dirExists)      


