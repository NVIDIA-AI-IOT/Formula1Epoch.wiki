
# Python Ctrl+C Exit Handler
To exit out of a forever loop using ctrl+c

    // Imports required
    import sys
    import signal

    // Listener
    def ctrlc_exit(signal, frame):
        sys.exit(0)

    // Run the listener
    signal.signal(signal.SIGINT, ctrlc_exit)