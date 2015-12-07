### Acquisition Client Test-Scenarios :
*  Direct Upload of Images on Server  
*  Fetch Record and Image Metadata  
*  Add Attachment/ User comments  
*  Add Overlay  
*  Add/ Remove of record property  
*  Remove record  

### Web Client Scenarios:  
_Using Selenium :_ 
  Case 1:  
        Login with valid user --> Select project --> Select Image --> Add Comments --> Add User Annotation --> Export
            Image MetaData --> Export Record MetaData

***

_Using org.apache.commons.httpclient.HttpClient Class :_

  

Login with valid user --> 
* Add Comment
* Add User Annotation
* Get ImageMetaData
* Get RecordMetaData