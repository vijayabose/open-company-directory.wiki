Welcome to the open-company-directory wiki!

_**# Welcome People to Join Hands**_

Open Company Directory is an open-source application for listing company information with contact person. Application is designed to use Goole Spreadsheet data from the cloud. This is a stand alone application which can be used in any application for pulling company related data from the cloud and display in any web page.

For instant use follow steps:

1. Create a google spread sheet in the following format:
  
[https://docs.google.com/spreadsheet/ccc?key=0AjGGBTWGiXngdEVIcmNpNXVpazNYbjhWQ0RvNzR2anc#gid=0](https://docs.google.com/spreadsheet/ccc?key=0AjGGBTWGiXngdEVIcmNpNXVpazNYbjhWQ0RvNzR2anc#gid=0)

2. Make sure you share and publish spread sheet for application to access

Sharing Google Spread Sheet:
@todo Images
Publish Google Spread Sheet:
https://support.google.com/drive/answer/37579?hl=en
@todo Images

3. Download application to your computer open config/appConfig.js and change 
    
    var key = '0AjGGBTWGiXngdEVIcmNpNXVpazNYbjhWQ0RvNzR2anc';
 
    To
    
    var key = '<your-key-from-google-spreadsheet>'

    How to get google spreadsheet key?
    
    When you open your google spreadsheet in a browser you can see your spread sheet unique url as follows:

    Example:
     https://docs.google.com/spreadsheet/ccc?key=0AjGGBTWGiXngdEVIcmNpNXVpazNYbjhWQ0RvNzR2anc#gid=0

    Here the hash value comes after key=XXXXXXXXXXXXXXXXXXXXXX... till #gid is your key in the above example it is '0AjGGBTWGiXngdEVIcmNpNXVpazNYbjhWQ0RvNzR2anc'


4. Save appConfig.js file
5. Go back to main folder
6. Open index.html in any browser

You are all set to see your new application running!!!!!