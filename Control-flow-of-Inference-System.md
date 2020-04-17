Our Web application has been built an Inference System using Serverless Computing.
The Inference System, DNN Inference System with coupled KNN System, is delivered data through each Endpoint.

1. Upload your pattern image using PUT Method then the image will be delivered to AWS Lambda for DNN Inference.
2. DNN Inference, it will be received a base64-encoded image, so you must decode the data.
3. In the DNN Inference system, To start with, the decoded data push to your deep learning model.
4. then you can get a 128-feature vector from.
5. the 128-feature vector will be pushed KNN Inference System,called Mining System, on your PUT moethod endpoint for KNN task.
6. The KNN Inference system return only three-clothes image to inference system.