Welcome to the scriptTool wiki!

The goal of scriptTool is to reduce boilerplate code and provide services that will occur in many scripts.  That way you can focus on the problem at hand.

ScriptTool provides your groovy scripts with the following:
1. A database connection (optionally applies Banner security)
1. A reporting object to simplify the generation of tabular reports.
1. Collect runtime parameters via the command line or prompt. Various check constraints can be applied to the user input to 
validate the input.
1. Provide some commonly used convenience variables and methods. dbname, username, and tr (translation routines)
1. Read/Parse csv files.
1. Generate and send email.
1. Execute OS Commands
1. Bind to service classes via serviceFactory()