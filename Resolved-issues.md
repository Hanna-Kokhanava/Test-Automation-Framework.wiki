# Proxy issue SELF_SIGNED_CERT_IN_CHAIN. Self signed certificate in certificate chain.
**Solution**

npm config set registry http://registry.npmjs.org/ (not recommended?)

# Chromedriver installation proxy issue
**Solution**

Install from mirror - add chromedriver_cdnurl=http://npm.taobao.org/mirrors/chromedriver property to the ..\nodejs\node_modules\npm\npmrc file

# Downloading Python failed - self signed certificate in certificate chain
**Solution**

* Install Python manually
* Set path (Windows) - path %path%;C:\Python