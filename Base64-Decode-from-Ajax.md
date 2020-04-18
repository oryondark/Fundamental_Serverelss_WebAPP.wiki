Maybe you can will be saw web connection throw method PUT or POST.<br>
Typically, in modern web template made connection code using Ajax such as the below code.

```javascript
function ajaxFileUpload(w, h){
  var form = $("#upload_form")[0];
  var formData = new FormData(form);
  $.ajax({
    type:"PUT",
    url:"http://Domain/endpoint_like_upload?width={0}&height={1}".format(w, h),
    data: formData,
    crossDomain: true,
    processData: false,
    contentType: "multipart/form-data",
    async: false,
    success:function(data){
      console.log("Success upload ! ");
    }
  });
}
```
In this example, You must develop to parse 'multipart/form-data' from you web app.<br>
Therefore, The data pushing such as upload using Ajax always send a capsuled your data using Base64.
So Here you can see the sample to decode the capsuled data.<br>
``` python
x = base64.b64decode(baseImg)
splited_x = x.split(b'\r\n') # splits header information
data_decoded_bytes = splited_x[?] # ? let it find your data idx.
```