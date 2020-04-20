let's find the pytorch=1.0 only cpu<br>
[previous whole version](https://download.pytorch.org/whl/cpu/torch_stable.html)<br>
[torch_1.0_cpuOnly](https://download.pytorch.org/whl/cpu/torch-1.0.0-cp36-cp36m-linux_x86_64.whl)<br>

remove cache and some files.<br>
[remove_cache.py](https://github.com/oryondark/Fundamental_Serverelss_WebAPP/blob/master/remove_python_cache.py)<br>
```
pip3.6 install -t . numpy 
pip3.6 install -t . torch-1.0.0-cp36-cp36m-linux_x86_64.whl
cd package_directory
python3.6 remove_cache.py
cd torch
remove below list
cd torch/lib/
rm -rf [
libcaffe2_module_test_dynamic.so
libcaffe2_detectron_ops.so
libonnxifi_dummy.so
libonnxifi.so
libmkldnn.so.0.14.0
torch_shm_manager
]

cd torch/
rm -rf caffe2
```

