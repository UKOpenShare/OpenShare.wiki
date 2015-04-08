
Module	message_bus
Owner:	neil@mediachannel
Work package:	WPx.y
Description:	this provides a centralized secure communication system for an instance of the OpenShare system


Method	message_bus.send_message()
Defined in:	message_bus
Description:	sends a message to the message switch
Parameters:
	Name:	m
	Type:	message
	Description:	a non-specific message

Returns:
	None
Is used in modules:	admin_ui, api_wrapper, filesystem_wrapper, message_bus, workflow_engine, workflow_ui
Responsible parties:	james@mirriad, john@ovation, neil@mediachannel, sam@smoke
Work packages:	WPx.y


Method	message_bus.get_message()
Defined in:	message_bus
Description:	called (possibly implicitly) by other modules to receive a message from the message switch
Parameters:
	None
Returns:
	Name:	m
	Type:	message
	Description:	a non-specific message

Is used in modules:	admin_ui, api_wrapper, filesystem_wrapper, message_bus, workflow_engine, workflow_ui
Responsible parties:	james@mirriad, john@ovation, neil@mediachannel, sam@smoke
Work packages:	WPx.y


Method call:	logger.log_message()
Implemented in:	logger
Called by:	message_bus
Description:	logs a message to persistent store
Parameters:
	Name:	m
	Type:	message
	Description:	a non-specific message

Returns:
	None
Responsible parties:	john@ovation, neil@mediachannel
Work packages:	WPx.y

