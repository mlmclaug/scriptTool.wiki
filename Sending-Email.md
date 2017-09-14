# Sending Email #

The Email class is a thin wrapper of the javax.mail object. Refer to their documentation for a complete discussion of the options.

The following is a example use case:


	edu.uvm.banner.Email e = email([host:"stmp.site.com", port:25])
	e.to = 'someaddress.site.com'
	e.send()

Some or all of the Email properties can be set via the standard groovy map constructor.  Above, we are setting host and port.  Also, site defaults can be set via the scripttool-config.groovy file(s).

The following is a list of the available Email properties:

### Host properties ###
* host - email host to use to send the email.
* port - port the host is listening on.
* starttls - true|false. The default is true.
* username - user name to use to authenticate to the smtp server, if required.
* password - password to use to authenticate to the smtp server, if required.

### Note properties ###

* from
* to
* cc
* bcc
* subject
* body
* attachments - a List of file names and/or File objects to attach.

