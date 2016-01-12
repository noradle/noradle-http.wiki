SCGI advantage over the old traditional CGI

* SCGI use permanent SCGI server process, not start process for every request like CGI, overhead is saved
* SCGI support distributed backend cross server machines, can use a cluster of backend SCGI server processes

SCGI is more simple than CGI

* every request/response cycle is processed in the only one connection between WEB server and SCGI server
* no need for multiplexing, cause one connection is serving only one request/response
* no need for type "end" frame, cause request/response body is followed by EOF
* no need for keep-alive, heart-beat, ping/pong mechanism, just simple
* no need for graceful quit protocol frame, cause connection is closed after serving the request