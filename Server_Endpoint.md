# Server::Endpoint

This function is part of the [Server](Server) class.

**Endpoint** is used to get the full URL to the ARDI server, including the signature needed when using a password-protected ARDI server.

## Return Value

A string containing the full URL to use.

Note that if you have not called [Connect](Server_Connect) on this object, authentication information (if required) might be missing.

## Parameters

**None**