## INTRODUCTION

This section specifically focuses on including multimedia functionality to dspace repository by embedding video playback and changing the visual theme in the repository. Before beginning, the developers of this project highly recommend you to maintain cool, because things at some point of time might seem not be working, but by vigilant and smart trouble shooting you can definitely rock. 
First of all you are required to prepare the dspace system to embed video playback. This can be done by installing the theme Mirage2 and its dependencies.

## INSTALL MIRAGE2 THEME

1). By default, DSpace does not build the Mirage 2 theme (as it lengthens the normal build process).  However, you can easily tell DSpace to build Mirage 2 by running the following from your [dspace-source] directory: 

`$ mvn package -Dmirage2.on=true`

If you wish to speed up the Mirage 2 build process, you can do so by pre-installing all of the Mirage 2 dependencies on your system (by default they will be downloaded each time you rebuild Mirage 

2).  This will significantly shorten the build process for Mirage 2. The steps to install the dependencies are: 

 ### Prerequisites for OSX / Linux
* GIT: If git is not installed in the system then download it using the following command given below:

`$ sudo apt-get install git-all`

* First download and install nvm:

`$ curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.31.7/install.sh | bash `

Then, close and reopen your terminal, and install a node version. We’ve been using v6.5.0 during the development of the theme, but it may very well work on other versions

`$ nvm install 6.5.0 `

* Bower

Install Bower using the node package manager npm, and -g means that we are installing bower globally.

`$ npm install -g bower`

* Grunt

`$ npm install -g grunt && npm install -g grunt-cli `

* Ruby

`$ curl -sSL https://get.rvm.io | bash -s stable --ruby`\

* Compass

`$ gem install sass -v 3.3.14`

`$ gem install compass -v 1.0.1`

### Enabling the theme

Add the following to the <themes> section of src/dspace/config/xmlui.xconf, replacing the currently active theme.

`$ <theme name="Mirage 2" regex=".*" path="Mirage2/" /> `

Now, if you run mvn package -Dmirage2.on=true in the dspace project root, bower will download all Mirage 2 dependencies, and Grunt will trigger a number of plugins to pre-process, concatenate and minify all the theme's resources.


### Customizing the theme

To create your own, customized version of Mirage 2, you can't do so in `src/dspace/modules/xmlui/src/main/webapp/themes`. Because of its build process, Mirage 2 works a little different. There is a separate module called xmlui-mirage2 in `src/dspace/modules/`. Any theme you put in that module will be considered a Mirage 2 based theme, and its theme folder only needs to contain the files that differ from the vanilla Mirage 2.

Code Changes


