## INTRODUCTION

This section specifically focuses on including multimedia functionality to dspace repository by embedding video playback and changing the visual theme in the repository. Before beginning, the developers of this project highly recommend you to maintain cool, because things at some point of time might seem not to be working, but by vigilant and smart trouble shooting you can definitely rock. 
First of all you are required to prepare the dspace system to embed video playback. This can be done by installing the theme Mirage2 and its dependencies.

## INSTALL MIRAGE2 THEME

1. By default, DSpace does not build the Mirage 2 theme (as it lengthens the normal build process).  However, you can easily tell DSpace to build Mirage 2 by running the following from your [dspace-source] directory: 

`$ mvn package -Dmirage2.on=true`

    `# WARNING: This command will only work if you've manually installed *all* the prerequisites for Mirage 2`
    `mvn package -Dmirage2.on=true -Dmirage2.deps.included=false`

If you wish to speed up the Mirage 2 build process, you can do so by pre-installing all of the Mirage 2 dependencies on your system (by default they will be downloaded each time you rebuild Mirage 2).  This will significantly shorten the build process for Mirage 

2. The steps to install the dependencies are: 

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

### Code Changes

The code changes were done to support the necessary and required functionality of dspace. Following are the changes done to reflect in the XMLUI mirage2 theme.

* **File type Registry**

DSpace utilizes a file format registry that lists file types known to DSpace. Registry entries for the mp4, webm, and WebVTT file formats were added to the registry, bitstream-formats.xml. The following is the code snippet in the bitstream-formats.xml

![](https://image.ibb.co/b6DUq5/Screenshot_from_2017_06_19_14_43_09.png )

.
![](https://image.ibb.co/f36Sck/Screenshot_from_2017_06_19_14_43_22.png )

These entries in the file type registry allow the theme to detect the presence of these files and to customize its view accordingly.The xml file shown here will configure file entries for new DSpace installations.

### Theming
The main customization to the Mirage2
theme for this project is a modification to the item view page that displays an embedded video playback area when the user is looking at video items. There are also changes to include and style the video.js plugin. First, the 
page-structure.xsl  file was modified to include the necessary css and Javascript files for the video.js tool.

![](https://image.ibb.co/cyHfV5/Screenshot_from_2017_06_19_14_47_47.png)

The item-view.xsl file checks for the existence of an mp4 and a webm file, and if any one of the both exist, displays the video playback area in the item view page.  The code uses the standard HTML5 video, source, and track elements. Video.js detects these elements and customizes them accordingly.

    <xsl:template name="itemSummaryView-DIM">

        <!-- V.T. Add HTML for the video in a videojs frame -->
 
        <xsl:if test="(./mets:fileSec/mets:fileGrp[@USE='CONTENT']/mets:file[@MIMETYPE='video/mp4']) or (./mets:fileSec/mets:fileGrp[@USE='CONTENT']/mets:file[@MIMETYPE='video/webm'])">

             <!-- V.T. Best guess at aspect ratio of most of our videos -->
             <video controls="controls" preload="none" style="width:100%; max-width:853px;" width="auto" height="auto" class="video-js vjs-default-skin" data-setup="">

                 <xsl:if test="./mets:fileSec/mets:fileGrp[@USE='MOVIEPOSTER']">
                     <xsl:attribute name="poster">
                         <xsl:value-of 
                            select="./mets:fileSec/mets:fileGrp[@USE='MOVIEPOSTER']/mets:file/mets:FLocat[@LOCTYPE='URL']/@xlink:href" />
                     </xsl:attribute>
                 </xsl:if>
                 
                 <source type="video/webm" >
                 <xsl:attribute name="src">
                     <xsl:value-of
                        select="./mets:fileSec/mets:fileGrp[@USE='CONTENT']/mets:file[@MIMETYPE='video/webm']/mets:FLocat[@LOCTYPE='URL']/@xlink:href" />
                 </xsl:attribute>
                 </source>

                <source type="video/mp4">
                <xsl:attribute name="src">
                    <xsl:value-of
                      select="./mets:fileSec/mets:fileGrp[@USE='CONTENT']/mets:file[@MIMETYPE='video/mp4']/mets:FLocat[@LOCTYPE='URL']/@xlink:href" />
                </xsl:attribute>
                </source>
                
               <!-- V.T. display captions -->
               <xsl:if test="./mets:fileSec/mets:fileGrp[@USE='CONTENT']/mets:file[@MIMETYPE='text/vtt']">

               <track kind="captions" srclang="en" label="English" default="default">
               <xsl:attribute name="src">
               <xsl:value-of
                 select="./mets:fileSec/mets:fileGrp[@USE='CONTENT']/mets:file[@MIMETYPE='text/vtt']/mets:FLocat[@LOCTYPE='URL']/@xlink:href" />
               </xsl:attribute>
               </track>
               </xsl:if>

              </video>
           <hr />
           </xsl:if>


        <!-- Generate the info about the item from the metadata section -->
        <xsl:apply-templates select="./mets:dmdSec/mets:mdWrap[@OTHERMDTYPE='DIM']/mets:xmlData/dim:dim"
        mode="itemSummaryView-DIM"/>

        <xsl:copy-of select="$SFXLink" />

        <!-- Generate the Creative Commons license information from the file section (DSpace deposit license hidden by default)-->
        <xsl:if test="./mets:fileSec/mets:fileGrp[@USE='CC-LICENSE' or @USE='LICENSE']">
            <div class="license-info table">
                <p>
                    <i18n:text>xmlui.dri2xhtml.METS-1.0.license-text</i18n:text>
                </p>
                <ul class="list-unstyled">
                    <xsl:apply-templates select="./mets:fileSec/mets:fileGrp[@USE='CC-LICENSE' or @USE='LICENSE']" mode="simple"/>
                </ul>
            </div>
        </xsl:if>

 
    </xsl:template>


## REFERENCES: 
For any issues related to mirage2 installation or video playback modifications please visit the following links :: 

* http://wiki.lib.sun.ac.za/index.php?title=SUNScholar/XMLUI_Theme/M2
* https://wiki.duraspace.org/display/DSDOC6x/Mirage+2+Configuration+and+Customization
* https://vtechworks.lib.vt.edu/bitstream/handle/10919/64774/c4lj_gilbertson_mcvoy_dspace_video.pdf?sequence=1


