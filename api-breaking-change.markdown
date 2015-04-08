## Persistent queues

### Main Changes Proposed

* Declaration of persistent queues in API def – implicitly (as methods), explicitly (as queue declarations)

* Distinguish between core services such as DB, inference engine, workflow engine, and non-core services such as workers.

* Creation of persistent queues at deployment time for core services

### Other changes Proposed

* System monitor makes sure services are always running – and only one at a time, and is able to restart

* Tear down when un-deploying

* Callback return queues are still ephemeral and anonymous.

* DB server makes listeners persistent


##  Structured calls:

        routing-key = <by default the same as the name of the called module>
        content-type = 'application/json'
        correlation-ID = <unique correlation ID for marrying requests to responses>
        reply-to = <our own response queue for replies>
        headers = {'message_type': 'rpc_request', 'method': <method>}
        body = <JSON representation of arguments>

_Note:_

_that **content-type** is a basic AMQP message property;  We deliberately do not use the name 'type' here -- this clashes with a deprecated message property in older AMQP specs._

_The **headers** field is what the AMQP spec calls 'application headers'._

## Structured results:

        routing-key = <the reply-to queue name given by the caller>
        content-type = 'application/json'
        correlation-ID = <correlation ID given in request>
        headers = {'message_type': 'rpc_response'}
        body = <JSON representation of response>

or:

        routing-key = <the reply-to queue name given by the caller>
        content-type = 'application/json'
        correlation-ID = <correlation ID given in request>
        headers = {'message_type': 'rpc_exception'}
        body = <JSON representation of exception message string>

_Possible web service adaptor[s] for RPC interface for third party integration_
