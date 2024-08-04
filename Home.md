Example usage for a Scripted REST API (you need to add multipart/form-data to the accepted request types):
```javascript
try {
  var data = new x_376096_multipart.Multipart().parse({
    stream: request.body.dataStream,
    contentType: request.getHeader('content-type'),
    fileOutput: 'attachment' // {attachment|base64|binary}
  });
catch (e) {
  gs.error('ill-formed multipart: ' + e);
}
```

Example Output (this is the fileupload formdata from a file upload on the portal "angular.do"):
```json
[
  {
    "key": "attachments_modified",
    "value": "true"
  },
  {
    "key": "sysparm_table",
    "value": "ZZ_YYsc_cart_item"
  },
  {
    "key": "sysparm_sys_id",
    "value": "<some sys id>"
  },
  {
    "key": "sysparm_nostack",
    "value": "yes"
  },
  {
    "key": "sysparm_encryption_context",
    "value": ""
  },
  {
    "key": "sysparm_ck",
    "value": "<session token>"
  },
  {
    "key": "attachFile",
    "value": {
      "content": "<base64 encoded data>",
      "fileName": "test.png",
      "contentType": "image/png"
    }
  }
]
```