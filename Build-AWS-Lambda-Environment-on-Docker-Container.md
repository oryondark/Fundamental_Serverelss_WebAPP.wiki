**Step 1**. Download DockerFile from the below link.<br>
[Amazon Container repository](https://github.com/lambci/docker-lambda)

**Step 2**. Build your Docker Container
```
docker build -t python{$version}-amzondocker .
```

**Step 3**. Run and Attach your container
```
sudo docker run -it --name container_alias container_image /bin/bash
```

**Step 4**. 
Let is get it!
```
#Usage example.
yum -y update

#Lambda Layer Package
mkdir python/lib/python3.6/site-packages
pip install -t . scikit-larn
python remove_cache.py
find . -name *.so | xargs strip
```


