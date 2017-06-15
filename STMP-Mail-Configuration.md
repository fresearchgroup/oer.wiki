# INTRODUCTION
In this wiki page we will concentrate on the steps followed during the SMTP email configuration. Before jumping straight to the configuration, let us try to understand the need of Simple Mail Transfer Protocol (SMTP) in the DSPACE, environment. 

## Why do we really need SMTP?
Email registration allows user to register and login using only email address. Users can then login using their email address and password for authentication. A user-name and a unique user ID is generated based on the user name part of the email address. SMTP provides a set of codes that simplify the communication of email messages between email servers (the network computer that handles email coming to you and going out).  When you send a message out, it's turned into strings of text that are separated by the code words (or numbers) that identify the purpose of each section. SMTP spells out and directs how your email moves from your computer's MTA to an MTA on another computer, and even several computers. For this project, POSTFIX is used as a Mail Transferring Agent.

## Steps to configure SMTP.

### Install Postfix
1. Install the postfix mail server. Postfix is a free and open-source mail transfer agent (MTA) that routes and delivers electronic mail, intended as an alternative to Sendmail MTA.
* Install postfix by running the following command on SMTP. 

  $ `sudo apt-get install postfix`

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

`    smtp_sasl_auth_enable = yes`

    `smtp_sasl_password_maps = static:YOUR-SMTP-USER-NAME-HERE:YOUR-SMTP-SERVER-PASSWORD-HERE`

    `smtp_sasl_security_options = noanonymous`

    `smtp_tls_security_level = encrypt`

    `header_size_limit = 4096000`

    `relayhost = [YOUR-SMTP-SERVER-IP-HERE]:587`

    `inet_interfaces = 127.0.0.1`


`* Save and close the file. Since you changed to inet_interfaces, stop and start Postfix, type`

    `$ sudo systemctl stop postfix`

    `$ sudo systemctl start postfix`

### Dspace settings



### Administrator Side Configuration 
If your internet connection is hosted by a college or any private server, then it might be the case that your machine's IP address is n't registered for relaying emails to another domain address(for example: smtp.gmail.com). If that is so, then each time you try to register a new user(through GUI), an error is thrown, even if postfix is working in the terminal.
Below is the screen-shot of the error which occurred in our case.

[[https://image.ibb.co/dAZh7k/Screenshot_from_2017_06_15_14_43_46.png]]

To fix the above error, contact the administrator of the host server.