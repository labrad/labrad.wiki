# Configuration

Each computer on the network which has a GPIB interface runs an instance of the [GPIB Bus server](https://github.com/martinisgroup/servers/blob/master/gpib_server.py).
Run the [GPIB Device Manager](https://github.com/martinisgroup/servers/blob/master/gpib_device_manager.py) on any computer on the network.
Finally, for each *type* of hardware device with which you will interact, run a server for that device type.
For example, if we will be working with one or more oscilloscopes (not necessarily of the same model!) we would write and run one instance of an Oscilloscope Server.

# When a device shows up on the GPIB interface

When an oscilloscope appears on a GPIB interface, it is detected by the GPIB Bus server on that computer.
The GPIB Bus reports the existence of the oscilloscope to the GPIB Device Manager.
The GPIB Device Manager pings the oscilloscope with `*IDN?` to find out what type of device it is.
The standard response to `*IDN?` is a comma separates string: `Manufacturer, Model, Serial number, Firmware level`.
Therefore, the response to `*IDN?` might be `Tektronix, TDS 2014B, 1234567, 12.34a`. 

When our Oscilloscope Server starts up, it tells the GPIB Device Manager what devices it cares about by registering tuples of `(Manufacturer, Model)` (we ignore serial number of firmware level because they *should* not affect the functionality of the device).
Therefore, when the GPIB Device manager receives the response to `*IDN?` it knows that the Oscilloscope Server is the one which cares about the new hardware device (i.e. the Tektronix 2014B).
The GPIB Device Manager notifies our Oscilloscope Server that there is a new hardware device by telling the Oscilloscope server the new devie's GPIB address, something like `GPIB0::4` (i.e. GPIB interface number 0, device number 4).

At this point, we can interact with our device like this:

```python
oscope = cxn.oscilloscope_server
oscope.select_device('GPIB0::4')
trace_data = oscope.get_trace()  # or whatever settings you have on your oscilloscope server
```


