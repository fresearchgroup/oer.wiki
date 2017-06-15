## INTRODUCTION
In this wiki page we will concentrate on the steps followed during the SMTP email configuration. Before jumping straight to the configuration, let us try to understand the need of Simple Mail Transfer Protocol (SMTP) in the DSPACE, environment. 

## Why do we really need SMTP?
Email registration allows user to register and login using only email address. Users can then login using their email address and password for authentication. A user-name and a unique user ID is generated based on the user name part of the email address. SMTP provides a set of codes that simplify the communication of email messages between email servers (the network computer that handles email coming to you and going out).  When you send a message out, it's turned into strings of text that are separated by the code words (or numbers) that identify the purpose of each section. SMTP spells out and directs how your email moves from your computer's MTA to an MTA on another computer, and even several computers. For this project, POSTFIX is used as a Mail Transferring Agent.

## Steps to configure SMTP.
1. Install the postfix mail server. Postfix is a free and open-source mail transfer agent (MTA) that routes and delivers electronic mail, intended as an alternative to Sendmail MTA.
* Install postfix by running the following command on SMTP. 

  `sudo apt-get install postfix`

A series pop-up windows will be displayed on the terminal, which asks the user to set parameters for enabling the mail server. 

[[https://image.ibb.co/m76b05/smtp_step1.png]]

* Choose a Internet with site in this step.

[[https://image.ibb.co/nLSzL5/smtp_internet_with_site.png]]

* Type fully qualified name of your domain such as smtp.domain-name.
[[https://image.ibb.co/kOCKnk/Step3.jpg]]

      