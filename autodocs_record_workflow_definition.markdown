
Data record	workflow_definition
Description:	filled in template, instances are stamped out from this
Fields:
	Name:	owner
	Type:	entity
	Description:	a person, organization or resource

	Name:	template
	Type:	workflow_template
	Description:	human-designed work process

	Name:	parameters
	Type:	json
	Description:	arbitrary JSON data, syntax to be defined

Is used in modules:	admin_ui, database, workflow_engine, workflow_ui
Is used in types:	workflow_instance
Responsible parties:	james@mirriad, neil@mediachannel, sam@smoke
Work packages:	WPx.y
