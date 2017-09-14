# Generating Reports #

The TabularReport class is a light weight reporting object used to generate 'well' tabular reports.

### Output Report file Name ###
The name of the output repport file can be specified on the command line with the -F{xx} flag. Values specified  via -F override the default path/name of the output report file.

The file name is resolved as follows:
* The default report file is {current directory}/{yourscript}.lis
* if {xx} is a directory path, the report file will be {xx}/{yourscript}.lis
* if {xx} is not a directory, the report file will be {xx}
* if -F and no other information is provided, the report output is sent to STDOUT.


### Defining the Report Layout ###

The rpt class is a TabularReport instance with the following properties and methods

* .lpp = lines per page (Dflt=55)
* .cpl = characters per line (Dflt=131)
* .addHead("left","center","right") - method to add page heading line(s)
* .addFoot("left","center","right") - method to add page heading line(s)
* .addColHead( width, 'L|C|R',{optional sprintf format}, ["Col label",...])
* .pl(x) - print line where x can be a string or list of column values to print.

For example:

	rpt.with {
		addHead(todaysDate, "University of Joe",{"Page " + delegate.pgno})
		addHead("", "Batch Email","TWREMAL")
		addHead("Email Letter Code: ${email_code}", "","")
		addFoot("", "*** Confidential ***", "")
		lpp = 55
		cpl = 80
	}
Note the use of the closure in the heading ({"Page " + delegate.pgno}) to get access to the rpt's pgno property.  

To disable paging, set the lpp property to 0 for continuous output.

Also, it can be convenient to set the page width after defining the columns as follows:

	rpt.cpl=rpt.colHeaders.sum {it.width}


### Defining the Report Columns ###

Columns are defined using the addColHead method.

	 r.addColHead( max column width, alignment (L|C|R)
           ,data format exprn, array of column labels one element per row)

For example:

	rpt.addColHead( 10, 'L',"",			["ID"])
	rpt.addColHead( 25, 'L',"",			["Name"])
	rpt.addColHead( 10, 'R',"% 10.2f",	["Good","Number"])

### Sending row data to the report ###

Print your report rows using the pl (printline) method.  Values are passed in as a List w/ one element per report column.

	rpt.pl(["Row 1", "Social, Joe", 22.123])

or as a variable number of arguments
    
	rpt.pl("Row 2", "Spade, Sam", 55)

or as a simple preformated line
    
	rpt.pl("Row 2 Spade, Sam    55.25")


### Sample Output ###
Based on the examples above, the following report Would be produced:
<pre>
	1/1/20XX                     University of Joe                           Page 3
	                                 Batch Email                             TWREMAL
	Email Letter Code: HOLD_REMIND                                               
	                                         Good
	ID        Name                         Number
	992222222 Smith, Jay29                 645.25
	993333333 Smith, Jay30                 667.50
	993333333 Smith, Jay31                 689.75
	993333333 Smith, Jay32                 712.00
	993333333 Smith, Jay33                 734.25
	993333333 Smith, Jay34                 756.50
	993333333 Smith, Jay35                 778.75
	993333333 Smith, Jay36                 801.00
	993333333 Smith, Jay37                 823.25
	993333333 Smith, Jay38                 845.50
	993333333 Smith, Jay39                 867.75
	994444444 Smith, Jay40                 890.00
	994444444 Smith, Jay41                 912.25
	994444444 Smith, Jay42                 934.50
	                              *** Confidential ***                              		
</pre>
