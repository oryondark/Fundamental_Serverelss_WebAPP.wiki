You can find the example code to build serverless web application<br>
[test code source](https://github.com/oryondark/Fundamental_Serverelss_WebAPP/blob/master/examples/webApp_template/index.html)
but you should be knew how does task javascript in WebApp. so i did provide the below.<br>
[web study link](https://stackify.com/web-application-architecture/)

and then, you can see the example.
```html
<!- file upload engine -->
  <form id='call_js_fileUpload' name="upload_form" method="post"  enctype="multipart/form-data">
    <input type="file" id="upload_test" text="uploadbutton"></input>
  </form>
```

```javascript
// Please, you must upload the image size of 64by64 only!
function ajaxFileUpload(w, h){
  var form = $("#call_js_fileUpload")[0];
  var formData = new FormData(form);
  $.ajax({
    type:"PUT",
    url:"API-Gateway-PUT-Method-Endpoint-toDNN",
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
