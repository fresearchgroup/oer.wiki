## Introduction
In this wiki page we will concentrate on the steps followed during the SMTP email configuration. Before jumping straight to the configuration, let us try to understand the need of Simple Mail Transfer Protocol (SMTP) in the DSpace, environment. 

## Why do we really need SMTP?
Email registration allows user to register and login using only email address. Users can then login using their email address and password for authentication. A user-name and a unique user ID is generated based on the user name part of the email address. SMTP provides a set of codes that simplify the communication of email messages between email servers (the network computer that handles email coming to you and going out).  When you send a message out, it's turned into strings of text that are separated by the code words (or numbers) that identify the purpose of each section. SMTP spells out and directs how your email moves from your computer's MTA (Mail Transferring Agent) to an MTA on another computer, and even several computers. For this project, POSTFIX is used as a Mail Transferring Agent.

## Steps to configure SMTP.

### Install Postfix
1. Install the postfix mail server. Postfix is a free and open-source mail transfer agent (MTA) that routes and delivers electronic mail, intended as an alternative to Sendmail MTA.
* Install postfix by running the following command on SMTP. 

  `$ sudo apt-get install postfix`

A series pop-up windows will be displayed on the terminal, which asks the user to set parameters for enabling the mail server. 

[[https://image.ibb.co/m76b05/smtp_step1.png]]

* Choose a Internet with site in this step.
The user will prompted 

[[https://image.ibb.co/nLSzL5/smtp_internet_with_site.png]]

* Type fully qualified name of your domain such as smtp.domain-name.

[[https://image.ibb.co/kOCKnk/Step3.jpg]]

The session will return back to the terminal.

### Install pluggable authentication modules

`$ sudo apt install libsasl2-modules postfix`

### Configure myhostname
* Edit /etc/postfix/main.cf, enter:

`$ sudo gedit /etc/postfix/main.cf`

* Set myhostname to FQDN as configured earlier
myhostname = smtp.cse.iitb.ac.in

* Edit the the file as follows:

    `smtp_sasl_auth_enable = yes`

    `smtp_sasl_password_maps = static:YOUR-SMTP-USER-NAME-HERE:YOUR-SMTP-SERVER-PASSWORD-HERE`

    `smtp_sasl_security_options = noanonymous`

    `smtp_tls_security_level = encrypt`

    `header_size_limit = 4096000`

    `relayhost = [YOUR-SMTP-SERVER-IP-HERE]`

    `inet_interfaces = 127.0.0.0/8`


* Save and close the file. Since you changed to inet_interfaces, stop and start Postfix, type

   ``` $ sudo systemctl stop postfix```

    ```$ sudo systemctl start postfix```

### Dspace settings
Following changes were made in dspace.cfg which is located in the folder: [dspace-source]/dspace/config/local.cfg.


    ##### Email settings ######

    #SMTP mail server (allows DSpace to send email notifications)
    mail.server = localhost

    #SMTP mail server authentication username and password (if required)
    #mail.server.username =sunakshitejwani@gmail.com
    #mail.server.password =dspace

    #SMTP mail server alternate port (defaults to 25)
    mail.server.port = 25

    #From address for mail
    #All mail from the DSpace site will use this 'from' address
    mail.from.address = sunakshitejwani@gmail.com    

    #Name of a pre-configured Session object to be fetched from a directory.
    #This overrides the Session settings above.  If none can be found, then DSpace
    #will use the above settings to create a Session.
    #mail.session.name = Session

    #When feedback is submitted via the Feedback form, it is sent to this address
    #Currently limited to one recipient!
    feedback.recipient = dspace-help@myu.edu

    #General site administration (Webmaster) e-mail
    #System notifications/reports and other sysadmin emails are sent to this address
    mail.admin = sunakshit17@cse.iitb.ac.in

    #Recipient for server errors and alerts (defaults to mail.admin)
    alert.recipient = ${mail.admin}

    #Recipient for new user registration emails (defaults to unspecified)
    #registration.notify =

    #Set the default mail character set. This may be overridden by providing a line
    #inside the email template "charset: <encoding>", otherwise this default is used.
    mail.charset = UTF-8

    #A comma-separated list of hostnames that are allowed to refer browsers to email forms.
    #Default behaviour is to accept referrals only from dspace.hostname
    mail.allowed.referrers = ${dspace.hostname}

    #Pass extra settings to the Java mail library. Comma-separated, equals sign between
    #the key and the value. For example:
    mail.extraproperties = mail.smtp.socketFactory.port=465, \
                       mail.smtp.socketFactory.class=javax.net.ssl.SSLSocketFactory, \
                       mail.smtp.socketFactory.fallback=false

    #An option is added to disable the mailserver. By default, this property is set to false
    #By setting mail.server.disabled = true, DSpace will not send out emails.
    #It will instead log the subject of the email which should have been sent
    #This is especially useful for development and test environments where production data is used when testing
    functionality.


    #mail.server.disabled = false



### Administrator Side Configuration 
If your internet connection is hosted by a college or any private server, then it might be the case that your machine's IP address is n't registered for relaying emails to another domain address(for example: smtp.gmail.com). If that is so, then each time you try to register a new user(through GUI), an error is thrown, even if postfix is working in the terminal.
Below is the screen-shot of the error which occurred in our case.

[[https://image.ibb.co/dAZh7k/Screenshot_from_2017_06_15_14_43_46.png]]

To fix the above error, contact the administrator of the host server. 

## References

https://amdmaher.wordpress.com/2013/05/26/configure-smtp-mail-server-on-dspace/
https://wiki.duraspace.org/display/DSDOC6x/Configuration+Reference#ConfigurationReference-DSpaceEmailSettings