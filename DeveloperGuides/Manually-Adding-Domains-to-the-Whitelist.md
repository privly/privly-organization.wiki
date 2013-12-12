The current version of the Chrome extension currently provides support for whitelisting domains in the user interface, but you have to manually add domains in the Firefox Extension.

## Chrome

Open the options window of the extension, and add CSV entries according to the directions.

## Firefox

If you want to play with your own content server to a platform before it has a UI to do so, this is the guide for you. Each of the extensions comes with a content script called privly.js. This Javascript file contains a regular expression: 

    privlyReferencesRegex: new RegExp(
      "\^(https?:\\/\\/){0,1}(" + //protocol
      "priv\\.ly\\/|" + //priv.ly
      "dev\\.privly\\.org\\/|" + //dev.privly.org
      "localhost\\/|" + //localhost
      "privlyalpha.org\\/|" + //privlyalpha.org
      "privlybeta.org\\/|" + //privlybeta.org
      "localhost:3000\\/" + //localhost:3000
      ")(\\S){3,}$","gi"),
      
If your domain is yourdomain.com, you only need to add:

    "yourdomain.com\\/|" +
    
like so:

    privlyReferencesRegex: new RegExp(
      "\^(https?:\\/\\/){0,1}(" + //protocol
      "yourdomain.com\\/|" +
      "priv\\.ly\\/|" + //priv.ly
      "dev\\.privly\\.org\\/|" + //dev.privly.org
      "localhost\\/|" + //localhost
      "privlyalpha.org\\/|" + //privlyalpha.org
      "privlybeta.org\\/|" + //privlybeta.org
      "localhost:3000\\/" + //localhost:3000
      ")(\\S){3,}$","gi"),
