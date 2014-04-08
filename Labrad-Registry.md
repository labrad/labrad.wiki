# Introduction
The LabRAD Registry is a file system with directories that contain key/value pairs.

You can directly interact with the Registry via the LabRAD Registry Editor, or programmatically.  

# Interface with Python

Once LabRAD is running you can interface with the Registry in a script.

```python
from labrad.wrappers import connectAsync

cxn = yield connectAsync()

reg = yield cxn.registry

context = yield cxn.context()   
```

To navigate to a directory in the registry

```python
# navigates to Clients\NI_DAQ_6341 Registry directory
# Second Boolean argument creates directories that do not exist
# context is given form the code run above
yield reg.cd(['Clients','NI_DAQ_6341'], True, context=context)
```
