To dump facts from the database, call the database.dump_facts JSON-RPC call, giving a list of API record types as the argument to the method. This will then give you every cell of the corresponding table entries in a list of (hopefully) self-explanatory (object-uri, property, value) triples.

(Python example: see api/rpc/rpc_database_client_test.py for the code)

    json_rpc.call('database.dump_facts', ['workflow_job'])

Note that every object also has a synthesized "_has_type" property that gives its record type.

So if a database table for a record type 'block' with attributes 'colour' and 'shape' (and the mandatory 'uri' field), had two objects in it, then you would call this:

    json_rpc.call('database.dump_facts', ['block'])

and might see something like this:

    [
      ['http://abcd/1', 'colour', 'green'],
      ['http://abcd/1', 'colour', 'cube'],
      ['http://abcd/1', '_has_type', 'block'],
      ['http://abcd/2', 'colour', 'red'],
      ['http://abcd/2', 'colour', 'sphere'],
      ['http://abcd/2', '_has_type', 'block']
    ]

as output.

To see more than one record type, just give multiple record types in the call, eg.

    json_rpc.call('database.dump_facts', ['block', 'person', 'place'])