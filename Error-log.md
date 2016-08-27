Any errors happened on network threads are written to file ProtocolSupport-errlog by ProtocolSupport.

IOExceptions caused by remote client already disconnected and ReadTimeoutExceptions are skipped. Filtering is based on exception message, so you must run your server under english utf-8 locale, or your log will be full of useless exceptions.