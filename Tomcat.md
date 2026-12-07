To deploy to tomcat
Change package.json homepage to "homepage": "miniPaint"

npm run build
mkdir /usr/share/tomcat/webapps/miniPaint
cp -r * /usr/share/tomcat/webapps/miniPaint

# Remove N/A directories and files from  /usr/share/tomcat/webapps/miniPaint.
rm -rf /usr/share/tomcat/webapps/miniPaint/.babelrc
rm -rf /usr/share/tomcat/webapps/miniPaint/examples
rm -rf /usr/share/tomcat/webapps/miniPaint/service-worker.js
rm -rf /usr/share/tomcat/webapps/miniPaint/src
rm -rf /usr/share/tomcat/webapps/miniPaint/tools
rm -rf /usr/share/tomcat/webapps/miniPaint/webpack.config.js

# Copy dist/* into miniPaint and not copying the dist directory does not work. 
# The dist directory must exist because dist path is hardcoded in maps.
# The bundle.js.map file needs to be in miniPaint directory.
cp /usr/share/tomcat/webapps/miniPaint/dist/bundle.js.map /usr/share/tomcat/webapps/miniPaint

# The images directory must remain.  The files were not bundle into the bundle.js file.

# This was the final set of files and directories left in the /usr/share/tomcat/webapps/miniPaint.
```
bundle.js.map
dist/
images/
index.html  
manifest-disabled.json  
MIT-LICENSE.txt  
package.json
SECURITY.md
```
