### How to emit a signal in a server

    Import Signal class
    from labrad.server import Signal

    # Create a LabRAD Signal object.
    onEvent = Signal( ID, signal_name, data_type)

    # e.g. ID = 543617.  The ID can be any number between X and XX
    # The ID number can not have a leading 0.

    # signal_name = 'signal: interesting information acquired'
    # This signal name is not trivial, it is what the client uses to connect to the signal
    #in this instance the client would call server.signal__interesting_information_acquired()
    #note the parsing of : and spaces 
    # data_type = 'i' for integer data.  These are the LabRAD data types.

    # Note this has to be done as a global class variable, i.e

    class ourserver( LabradServer):
        onEvent = ...
        ...
    def initServer(self):
        ...

[LabRAD data types](http://sourceforge.net/apps/trac/pylabrad/wiki/DataTypes)

### A simple example of a server emitting a signal

from labrad.server import LabradServer, setting, Signal
from twisted.internet import reactor
from twisted.internet.defer import inlineCallbacks
import labrad

class EmitterServer(LabradServer):

    """
    Basic Emitter Server
    """
    name = 'Emitter Server'
    
    onEvent = Signal(123456, 'signal: emitted signal', 's')
    
    def initServer(self):
        return None
        
    @setting(1, 'Emit Signal', returns='')
    def emmitSignal(self, c):
        self.onEvent('Output!')


### How to setup Listeners

### How to receive a signal in a simple client

    import labrad
    from labrad.wrappers import connectAsync
    from twisted.internet.defer import inlineCallbacks, returnValue
    from twisted.internet import reactor
    @inlineCallbacks
    def connect():
        def printSignal(x,y):
            print x,y
            reactor.stop()
    cxn = yield connectAsync()
    server = yield cxn.data_vault
    #context = yield cxn.context()
    yield dv.signal__new_dataset(99901)#, context = context)
    yield dv.addListener(listener = printSignal, source = None, ID = 99901)#, context = context)
    print 'now listening'
    reactor.callWhenRunning(connect)
    reactor.run()