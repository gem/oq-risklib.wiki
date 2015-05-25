After you have installed MacPorts, you need to install the OpenQuake Risklib dependencies:

```bash
$ sudo port install py27-futures py27-h5py py27-lxml py27-mock py27-nose py27-numpy py27-psutil py27-scipy py27-shapely
```

oq-risklib must be in the `PYTHONPATH`.
