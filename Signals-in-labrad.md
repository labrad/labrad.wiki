### How to emit a signal in a server

    Import Signal class
    from labrad.server import Signal

    # Create a LabRAD Signal object.
    onEvent = Signal( ID, signal_name, data_type)

    # e.g. ID = 543617.  The ID can be any number between X and XX
    # The ID number can not have a leading 0.

    # signal_name = 'signal: interesting information acquired'
    # Put helpful information for the user about the signal into this string.

    # data_type = 'i' for integer data.  These are the LabRAD data types.

    # Note this has to be done as a global class variable, i.e

    class ourserver( LabradServer):
        onEvent = ...
        ...
    def initServer(self):
        ...

[LabRAD data types](http://sourceforge.net/apps/trac/pylabrad/wiki/DataTypes)

### Call that signal:
    onEvent( data, listeners)
    """
    Is onEvent a function or a class?
    """
    # e.g. data = 34
    # e.g. listeners = None if message is sent to everyone listening
    # or  listeners = set(context.ID) to send to a particular listener of that context
    Even if signal requires no parameters, still need to do self.onEvent(None).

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