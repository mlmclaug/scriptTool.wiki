# Reading CSV Files #

The csv class is a thin wrapper of the org.apache.commons.csv object. For a complete discussion of the available features refer to their documantation.

The following is an example typical use case:

	// Process each row in the file and print report line
	csv.fetchAll(fnm, {r -> 
		String msg = insert_row(r)
		rpt.pl r.PatientNumber, r.PatientName, r.Compliance, msg
	 })


The csv.setParser method is a convenience method used to set typical format options:

	csv.setParser( List ch = [], skipHeader = true)

ch - an optional list if column names used to name the cell values in the map representing each row. If not supplied, the values in first row of the file will be used.

skipHeader - ignore first row (true|false}.

The csv.rowParseFmt property is an instance of the org.apache.commons.csv.CSVFormat.  See the Apache documentation.