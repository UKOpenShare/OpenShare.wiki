
Module	workflow_engine
Owner:	james@mirriad
Work package:	WPx.y
Description:	this performs the low-level operations needed to actually run workflows


Method	workflow_engine.run_workflow()
Defined in:	workflow_engine
Description:	this runs a workflow, given a workflow definition
Parameters:
	Name:	w
	Type:	workflow_definition
	Description:	filled in template, instances are stamped out from this

Returns:
	None
Is used in modules:	workflow_engine, workflow_ui
Responsible parties:	james@mirriad
Work packages:	WPx.y


Method	workflow_engine.get_performance_data()
Defined in:	workflow_engine
Description:	this gets performance data, typically in the form of annotations that can be combined with other low-level workflow data to make it more informative
Parameters:
	None
Returns:
	Name:	p
	Type:	A list of performance_data
	Description:	a measured observation of system performance

Is used in modules:	performance_monitoring, workflow_engine
Responsible parties:	james@mirriad, tim@mirriad
Work packages:	WPx.y


Method call:	cloud.reserve_resources()
Implemented in:	cloud
Called by:	workflow_engine
Description:	reserves cloud resources in a transactional manner
Parameters:
	Name:	a
	Type:	action_spec
	Description:	a specification of an action to be performed

Returns:
	Name:	r
	Type:	resource_token
	Description:	an opaque token that can be used to refer to, and release, resources

Responsible parties:	james@mirriad, poonam@imperial
Work packages:	WPx.y


Method call:	cloud.release_resources()
Implemented in:	cloud
Called by:	workflow_engine
Description:	releases resources reserved by reserve_resources operation
Parameters:
	Name:	r
	Type:	resource_token
	Description:	an opaque token that can be used to refer to, and release, resources

Returns:
	None
Responsible parties:	james@mirriad, poonam@imperial
Work packages:	WPx.y


Method call:	decision_engine.query_resources_available()
Implemented in:	decision_engine
Called by:	workflow_engine
Description:	this queries whether resources are available for an action to be performed
Parameters:
	Name:	a
	Type:	action_spec
	Description:	a specification of an action to be performed

Returns:
	Name:	d
	Type:	decision
	Description:	a yes/no decision, likely accompanied by metadata

Responsible parties:	james@mirriad, jazz@imperial
Work packages:	WPx.y


Method call:	decision_engine.query_permission()
Implemented in:	decision_engine
Called by:	workflow_engine
Description:	this queries whether an action is permitted to be performed, based on the facts available to the inference engine
Parameters:
	Name:	a
	Type:	action_spec
	Description:	a specification of an action to be performed

Returns:
	Name:	d
	Type:	decision
	Description:	a yes/no decision, likely accompanied by metadata

Responsible parties:	james@mirriad, jazz@imperial, john@ovation
Work packages:	WPx.y


Method call:	performance_predictor.query_performance_prediction()
Implemented in:	performance_predictor
Called by:	workflow_engine
Description:	this estimates the predicted performance of an action, based on the facts available to the inference engine
Parameters:
	Name:	a
	Type:	action_spec
	Description:	a specification of an action to be performed

Returns:
	Name:	p
	Type:	performance_prediction
	Description:	a set of numerical predictions, likely accompanied by metadata

Responsible parties:	james@mirriad, jazz@imperial, tim@mirriad
Work packages:	WPx.y


Method call:	cloud.do_api_call()
Implemented in:	cloud
Called by:	workflow_engine
Description:	actually performs a real cloud API operation
Parameters:
	Name:	x
	Type:	XML_query
	Description:	an XML-formatted query

Returns:
	Name:	x
	Type:	XML_result
	Description:	an XML-formatted result

Responsible parties:	james@mirriad, john@ovation, poonam@imperial
Work packages:	WPx.y


Method call:	cloud.reserve_resources()
Implemented in:	cloud
Called by:	workflow_engine
Description:	reserves cloud resources in a transactional manner
Parameters:
	Name:	a
	Type:	action_spec
	Description:	a specification of an action to be performed

Returns:
	Name:	r
	Type:	resource_token
	Description:	an opaque token that can be used to refer to, and release, resources

Responsible parties:	james@mirriad, poonam@imperial
Work packages:	WPx.y


Method call:	message_bus.send_message()
Implemented in:	message_bus
Called by:	workflow_engine
Description:	sends a message to the message switch
Parameters:
	Name:	m
	Type:	message
	Description:	a non-specific message

Returns:
	None
Responsible parties:	james@mirriad, john@ovation, neil@mediachannel, sam@smoke
Work packages:	WPx.y


Method call:	message_bus.get_message()
Implemented in:	message_bus
Called by:	workflow_engine
Description:	called (possibly implicitly) by other modules to receive a message from the message switch
Parameters:
	None
Returns:
	Name:	m
	Type:	message
	Description:	a non-specific message

Responsible parties:	james@mirriad, john@ovation, neil@mediachannel, sam@smoke
Work packages:	WPx.y

