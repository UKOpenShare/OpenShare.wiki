
Module	test
Owner:	neil@mediachannel.ltd.uk
Work package:	WPx.y
Description:	


Method	test.no_op()
Defined in:	test
Description:	does nothing
Parameters:
	None
Returns:
	None
Is used in modules:	rpc_tester, test
Responsible parties:	neil@mediachannel.ltd.uk
Work packages:	WPx.y


Method	test.echo()
Defined in:	test
Description:	polymorphic (!) identity function
Parameters:
	Name:	x
	Type:	anything
	Description:	polymorphic, just for R&D/testing at the moment

Returns:
	Name:	result
	Type:	anything
	Description:	polymorphic, just for R&D/testing at the moment

Is used in modules:	rpc_tester, test
Responsible parties:	neil@mediachannel.ltd.uk
Work packages:	WPx.y


Method	test.throw_exception()
Defined in:	test
Description:	does what it says
Parameters:
	None
Returns:
	None
Is used in modules:	rpc_tester, test
Responsible parties:	neil@mediachannel.ltd.uk
Work packages:	WPx.y


Method	test.double()
Defined in:	test
Description:	double the input number
Parameters:
	Name:	x
	Type:	int
	Description:	an integer

Returns:
	Name:	result
	Type:	int
	Description:	an integer

Is used in modules:	rpc_tester, test
Responsible parties:	neil@mediachannel.ltd.uk
Work packages:	WPx.y


Method	test.hello()
Defined in:	test
Description:	say "hello"
Parameters:
	None
Returns:
	Name:	message
	Type:	string
	Description:	a string, interpreted as UTF-8

Is used in modules:	rpc_tester, test
Responsible parties:	neil@mediachannel.ltd.uk
Work packages:	WPx.y


Method	test.factorial()
Defined in:	test
Description:	factorial of input number
Parameters:
	Name:	x
	Type:	int
	Description:	an integer

Returns:
	Name:	result
	Type:	int
	Description:	an integer

Is used in modules:	rpc_tester, test
Responsible parties:	neil@mediachannel.ltd.uk
Work packages:	WPx.y


Method	test.fibonacci()
Defined in:	test
Description:	fibonacci function of input number
Parameters:
	Name:	x
	Type:	int
	Description:	an integer

Returns:
	Name:	result
	Type:	int
	Description:	an integer

Is used in modules:	rpc_tester, test
Responsible parties:	neil@mediachannel.ltd.uk
Work packages:	WPx.y


Method	test.fibonacci_binet()
Defined in:	test
Description:	fibonacci function of input number, explicit formula
Parameters:
	Name:	x
	Type:	int
	Description:	an integer

Returns:
	Name:	result
	Type:	int
	Description:	an integer

Is used in modules:	rpc_tester, test
Responsible parties:	neil@mediachannel.ltd.uk
Work packages:	WPx.y


Method	test.clear_triple_store()
Defined in:	test
Description:	
Parameters:
	None
Returns:
	None
Is used in modules:	rpc_tester, test
Responsible parties:	neil@mediachannel.ltd.uk
Work packages:	WPx.y


Method	test.store_triple()
Defined in:	test
Description:	store a triple into a table
Parameters:
	Name:	input_triple
	Type:	test_triple
	Description:	a thing for a triple store

Returns:
	None
Is used in modules:	rpc_tester, test
Responsible parties:	neil@mediachannel.ltd.uk
Work packages:	WPx.y


Method	test.read_all_triples()
Defined in:	test
Description:	
Parameters:
	None
Returns:
	Name:	result
	Type:	A list of test_triples
	Description:	a thing for a triple store

Is used in modules:	rpc_tester, test
Responsible parties:	neil@mediachannel.ltd.uk
Work packages:	WPx.y


Method	test.sleep()
Defined in:	test
Description:	
Parameters:
	Name:	seconds
	Type:	int
	Description:	an integer

Returns:
	None
Is used in modules:	rpc_tester, test
Responsible parties:	neil@mediachannel.ltd.uk
Work packages:	WPx.y

