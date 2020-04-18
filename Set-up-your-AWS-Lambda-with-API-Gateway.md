Assume that you had been built Endpoint of AWS API gateway which has a two endpoint of DNN and KNN.
```
PUT /upload 
deliver your pattern image to DNN

PUT /knn
request KNN from your DNN 
```

May be the Web Application, to start with, set to upload your pattern image.<br>
```javascript
function ajaxFileUpload(w, h){
  var form = $("#upload_test")[0];
  var formData = new FormData(form);
  $.ajax({
    type:"PUT",
    url:"Endpoint",
    data: formData,
    crossDomain: true,
    processData: false,
    contentType: "multipart/form-data",
    async: false,
    success:function(data){
      console.log(data);
    }
  });
}
```
Above the code, url is one of the API Gateway Endpoint to deliver the image to DNN System(AWS Lambda).


If you can find the requests code for KNN System.<br>
```python
def req_knn(feature):
    url = 'Endpoint KNN Mining System'

    headers = {'Content-Type': 'image/jpeg'}
    res = http.request("PUT", url, body=feature.tobytes(), headers=headers)
    return res
```

In this code, variable of url is to delivery your data to KNN System(AWS Lambda).<br>

