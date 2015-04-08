## Inference Engine Requirements: AC and Capabilities

### 10/03/2015
#### New method: /list_for_user

INPUT: same request format as for /evaluate
eg

       {"subject":{"uri":"openshare:user/ajakubowski"},"action":{},"target":{}}

OUTPUT: 

A list of policies that refer to this user in their subject field, extended by inference to include roles, groups etc. Eg all these policies give access to user Adam:

      {"policyType":"access","metadata":{"title":"Smoke can delegate Mirriad's transcoder","timestamp":"2015-03-02T16:56:47.147+0000","creator":"openshare:user/TimHarris"},"subject":{"uri":"openshare:user/ajakubowski"},"action":{"uri":"openshare:action/delegate"},"target":{"uri":"openshare:resource/transcoder-1"},"constraints":{}}
      {"policyType":"access","metadata":{"title":"Smoke can delegate Imperial's transcoder","timestamp":"2015-03-02T16:56:47.147+0000","creator":"openshare:user/jazz"},"subject":{"uri":"openshare:user/ajakubowski"},"action":{"uri":"openshare:action/delegate"},"target":{"uri":"openshare:resource/transcoder-0"},"constraints":{}}
      {"policyType":"access","metadata":{"title":"Mirriad transcoder to Smoke","timestamp":"2015-03-02T16:56:47.147+0000","creator":"openshare:user/TimHarris"},"subject":{"org":["openshare:org/smoke-mirrors-uk"]},"action":{"uri":"openshare:action/transcode"},"target":{"uri":"openshare:resource/transcoder-1"},"constraints":{"fact":true}}
      {"policyType":"access","metadata":{"title":"Imperial transcoder to Smoke","timestamp":"2015-03-02T16:56:47.147+0000","creator":"openshare:user/jazz"},"subject":{"org":["openshare:org/smoke-mirrors-uk"]},"action":{"uri":"openshare:action/transcode"},"target":{"uri":"openshare:resource/transcoder-0"},"constraints":{}}


#### Change to return value from a policy evaluation

JSON now includes a list called 'info' which contains a back-to-front sequence of the steps that were *true* in the Prolog matching process.

INPUT: a request, eg

      {"subject":{"uri":"openshare:user/amcconnell"},"action":{"uri":"openshare:action/transcode"},"target":{"uri":"openshare:resource/transcoder-0"},"timestamp":"2015-03-10T12:56:25.960+0000"}

OUTPUT:

    {
      "result":"permit", // or "deny"
      "policyMatch":{
            "policyType":"access",
            "metadata":{},
            "subject":{"org":["openshare:org/ovation-uk"]},
            "action":{"uri":"openshare:action/transcode"},
            "target":{"uri":"openshare:resource/transcoder-0"},
            "constraints":{}
        },
        "info":["permit", "'policy match'", "constraints{}", "action{uri:'openshare:action/transcode'}", "target{uri:'openshare:resource/transcoder-0'}", "subject{org:['openshare:org/ovation-uk']}", "subject{org:['openshare:org/ovation-uk']}", "start"]

    }

### 18/02/2015
#### Retrieve policies by exact matching on policy attributes.

Send a policy object to the /list method to retrieve a list of policies that match *exactly* on the attributes given.

     Method "list" + the following JSON:

    {
        "policyType":"access",
        "metadata":{},
        "subject":
        {
            "uri":"openshare:user/ajakubowski"
        },
        "action":
        {
             "uri":"openshare:action/transcode"
        },
        "target":{},
        "constraints":{}
     }

Returns all the policies that allow Adam to transcode from which the target resources can be extracted.

### 06/01/2015
#### Latest Policy Format

New metadata field 'creator' in policy.

    POLICY
    { 
        "metadata": {
                "title": "Policy-123",
                "timestamp": "2014-12-02T14:27:12.621+0000",
                "creator":"openshare:user/tim"

        },
        "subject" : {
                "uri": "openshare://something/very/precise",
                "firstName": "Jacintha",
                "lastName": "Mack Smith",
                "email": "****@doc.ic.ac.uk",
                "group": "[design]",
                "role": "[editor,admin]", 
                "org": "[Films-R-Us]",
                "location": "Auckland"
	} ,
        "action": { 
              "uri": "openshare:action/read"
        },
        "target": { 
              "uri": "openshare:toystory4/final/edit"
        },
        "constraints": { 
                "daysOfWeek": "[mon,tue,wed,thu,fri,sat,sun]",
                "startAfter": "2014-11-20T12:17:35.418+0000",
                "startBefore": "2014-11-22T12:17:35.418+0000",
                "finishAfter": "2014-11-20T12:17:35.418+0000",
                "finishBefore": "2014-11-22T12:17:35.418+0000",
        }

    }
   

    REQUEST
    {
         "subject":{"uri":"openshare:user/kiwi"},
         "action":{"uri":"openshare:action/write"},
         "target":{"uri":"openshare://resource/MirriadSFTP"},
         "timestamp":"2015-01-09T12:11:43.656+0000"
     }


### 15/12/2014
#### Change to return value from a policy evaluation

The returned JSON now includes a "policyMatch" object containing the policy which resulted in the request being denied or granted. This may be a "access" or a "denial" policy.

    {
      "result":"permit", // or "deny"
      "policyMatch":{
               "subject":{"org":["openshare:org/mirriad-uk"]},
               "action":{"uri":"openshare:action/write"},
               "target":{"uri":"openshare:resource/storage1"},
               "constraints":{"startAfter":"T08:30:00+0000","daysOfWeek":["mon","sat","fri"]},
               "policyType":"access", // or "denial"
               "metadata":{}
       }
    }


If the request is denied because there is **no matching policy at all**, the policyMatch object will contain nulls thus:

    {
      "result":"deny",
      "policyMatch" {
                    "subject":null,
                    "action":null,
                    "target":null,
                    "constraints":null,
                    "policyType":null,
                    "metadata":null
      }
    }

### 08/12/2014
#### Fetching Policies using "list"

All the top-level JSON objects in the schema must be present, but can be empty. These objects are subject, target, action, constraints, policyType, metadata.

Any attributes included in each of these objects will be used to match policies. So the more attributes that are specified in the request, the narrower the search. 

For example, this JSON is asking for all access policies (policies are either 'access' or 'denial') that apply to a person in the group called "good group", where the policy title is "Policy-0":

    {
      "subject":{"group":["good group"]},
      "action":{},
      "target":{},
      "constraints":{},
      "policyType":"access",
      "metadata":{"title":"Policy-0"}
     }

The top-level objects must be in the request or there will be an error. But if you don't want to match on any sub-level attribute, you must leave it out of the request altogether.

For example, if you were to send this request with an timestamp field present, even though it's empty, it will try to match on the policies that have empty timestamps only. So you'll get nothing back since all policies have timestamps.

    {
      "subject":{"group":["good group"]},
      "action":{},
      "target":{},
      "constraints":null,
      "policyType":"access",
      "metadata":{"title":"Policy-0", timestamp:""}
     }

#### Prolog Schema for Evaluation Requests 

      :- register_schema(request_schema, _{
    type: dict,
    keys: _{
    		timestamp: 	_{ type: atom },
            subject:    _{ type: dict, keys: _{ uri: _{ type: atom }, group: _{ type: list, items: _{ type: atom} }, role: _{ type: list, items: _{ type: atom} }, org: _{ type: list, items: _{ type: atom} }, location: _{ type: atom }, firstName: _{ type: atom }, lastName: _{ type: atom }, email: _{ type: atom } }  }, 
            target:     _{ type: dict, keys: _{ uri: _{ type: atom }, location: _{ type: atom }, resourceType: _{ type: atom } }  }, 
            action:     _{ type: dict, keys: _{ uri: _{ type: atom } }  } 
	
	}}).


#### Prolog Schema for Policies 

Use this schema for adding, removing and searching for policies.

      :- register_schema(policy_schema, _{
    type: dict,
    keys: _{ 
    		%policySet: 	 _{ type: atom }, 
    		policyType:  _{ type: atom }, 
    		constraints: _{ type: dict, keys: _{ daysOfWeek: _{ type: list, items: _{ type: atom} }, startAfter: _{ type: atom }, startBefore:_{ type: atom },finishAfter: _{ type: atom },finishBefore:_{ type: atom } } },
    		subject: 	 _{ type: dict, keys: _{ uri: _{ type: atom }, group: _{ type: list, items: _{ type: atom} }, role: _{ type: list, items: _{ type: atom} }, org: _{ type: list, items: _{ type: atom} }, location: _{ type: atom }, firstName: _{ type: atom }, lastName: _{ type: atom }, email: _{ type: atom } }  }, 
    		target: 	 _{ type: dict, keys: _{ uri: _{ type: atom }, location: _{ type: atom }, resourceType: _{ type: atom } }  }, 
    		action:		 _{ type: dict, keys: _{ uri: _{ type: atom } }  },
    		metadata:    _{ type: dict, keys: _{ title: _{ type: atom }, timestamp: _{ type: atom } } }
    }}).



### 03/11/2014

#### Policy schema:

Multiples in [lists]

Date/time values in format **yyyy-MM-dd HH:mm**

The policy engine works with: 

1. Facts: exact matches. These are attributes which the user needs to supply in the request, in order that the system can match them to policies. They include things like role, email, location. If they are not supplied in the request, the information must be available in the system.
2. Rules: logical matches. E.g. time / performance based considerations for getting a job done, or account-related attributes such as whether the user is in credit. These would be calculated rather than supplied in the request.

#### JSON policy schema:

* startBefore: datetime
* startAfter: datetime
* ... _(need some more of these)_
* Subject { uri, firstName, lastName, email, [location], [role], [org] }
* Action { uri }
* Target { uri, [location] }

#### JSON request schema:

* timestamp: datetime
* Subject: { uri, [role], [org], firstName, lastName, email } // _who is asking?_
* Action: { uri } // _what action do they wish to perform?_
* Target: { uri, [location] } // _on what resource_?

#### Composing Policies

If policies can be composed in a structured way through the UI, the following tables will be necessary:

* User
* Role
* Action
* Resource
* Organization
* User->Organization linktable
* User->Role linktable

The alternative is letting the administrator write their own free-text JSON, with all the usual problems to do with dirty data that implies.

#### Example JSON to send to policy engine

Sent to **policy.add**, the following rule would mean that:

_The entity with this uri, can perform action identified by this uri, on resource with this uri, starting any time between 4/11/2014 at 14.26 and 6/11/2014 at 14.26:

{
 "startAfter":"2014-11-04 14:26",
 "startBefore":"2014-11-06 14:26",
 "subject":{"uri":"openshare-user","role":["admin","user"]},
 "action":{"uri":"read"},
 "target":{"uri":"file geh"}}
} 

If sent to **policy.evaluate**, it would be asking:

_Can the entity with this uri perform the action with this uri, on resource with this uri?_

If sent to **policy.list**, this request: 

{
 "subject": {"uri":"openshare://user/****@smoke-mirrors.co.uk"},
 "action": {"uri":"openshare://action/edit"}
}

_would be asking: which resources can Sam edit?_


## 16/09/2014

Example Rule: Any admin at Smoke and Mirrors can transcode anything, anywhere at any time.

    { 
       "action": { "name":"transcode" },
       "subject": { "org":"Smoke and Mirrors","role":"admin" },
       "target": {}     
    }

Question: will the following JSON request pass or fail?

     {
       "action": { "name":"transcode", "datetime":"12-09-2014 16:32:02" },
       "subject": { "email": "****@smoke-mirrors.co.uk"},
       "target": {"uri":"openshare://file/uri-of-resource/path/to/file/or/folder/on/resource/file.ext", "location":"storage1" }
     }

Answer: even though the attributes in the request don't match the rule, it should reasonably pass, if subject "****@smoke-mirrors.co.uk" works at Smoke & Mirrors and has the admin role.

So where does the policy engine find out the extra details it needs (role, organisation)? It can be sent them in the request or it can look them up. Since we don't have a user database yet (?) or any other information points


## 1. Access Control 

Inference engine uses facts and rules to reach yes/no answers on access.

Policies contain rules which apply to resources or users or actions.

Permissions are based on the action and attributes of the **subject** (user) and the **target** (resource).

Permission is granted or denied based on matching between incoming request _attributes_, possibly with additional _annotation from the knowledge base_, and the _rules_ expressed in the **policy**.

To define:

	1. The request format (the API)

	2. The policy format (rules file)

	3. Attributes used in the REQUEST: user token, resource id...

	4. Attributes used in the RULES (loaded policies): name, id, role...

	5. Attributes from elsewhere (facts, database)

### Request format
````
RuleEngine.authorize( subject, action, target );
````

Response: **Permit/Deny** where all params are json strings and: 


	subject = the authenticated user's attributes
	action = a named action, with a match in the policy file
	target = resource attributes; as much as necessary to define the resource 

Default policy files will exist at Project level and should then be edited. Default access is given to admin or owner. Policies can be fine grained: project, service, folder, user

### Policy format

`policy.json` will be parsed to Prolog predicates. Incoming requests will be parsed and matched against these rules

Rules can be expressed in terms of __action__ or __subject__ or __target__

#### Action-centric format
````
	<action>:<who and on what>
````
e.g.
````
	create_instance : subject.role='admin'
	access_file : (subject.org='imperial' and file.name='xxx.jpg')
	edit_movie : subject.eye.colour='blue'
	list_files : target.folder.name.contains='proxy'
````
#### Subject-centric format
````
<user> : <allowed actions and resources>
````
e.g.
````
	jazz@imperial : (action.name='PUT' and target.name='PROJECT_A')
	'stratigen ltd' : (target.name='/PROJECT_A/*' and action.name='read')
````

#### Target-centric format
````
< resource> : <who can do what>
````
e.g.
````
	'PROJECT_A/master' : subject.name='jazz' and action.name='delete'
````

## 2. Identifying Attributes

	Subject, Action, Resource metadata **need to flesh this out**

## 3. Example Policy File

Incoming requests must match on all attributes in the rule in order to get a _Permit_ result. Extra attributes may be fetched into working memory e.g. user attributes. Rules with the same name are __ors__ of each other, lists within rules are __ands__ with each other. 

_JSON is clear and standardized but would require parsing for evaluation_

1.  Role admin can do anything with resource `PROJECT_A` if they are in the same project
````
	"target:/PROJECT_A" : 
	{
	  "subject": 
	  [
	  	{"role": "admin"},
	  	{"project.id": "$(target.project.id)"}    	
	  ]  
	  "action": []
	}
````
	
2. Or, users at Imperial AND Smoke AND Stratigen can delete target `PROJECT_A`
````
	"target:/PROJECT_A" : 
	{
	  "subject": 
	  [
	  	{"org": "imperial"},
	  	{"org": "smoke and mirrors"},
	  	{"org": "stratigen ltd"}
	  ],  
	  "action": 
	  [
	  	{"name": "DELETE"}
	  ]  
	}
````

3. Or, users at Stratigen can PUT and GET on target `PROJECT_A`
````	
	"target:/PROJECT_A" : 
	{
	  "subject": 
	  [
	  	{"org": "stratigen ltd"}
	  ],	  
	  "action": 
	  [
	  	{"name": "PUT"},
	  	{"name": "GET"}
	  ], 	  
	}
````

4. Someone can assign admin rights to someone else (the **target**) if they are admin and target user is in the same project with role 'member'
````
	"action:delegate_admin_role" : 
	{
	  "subject": 
	  [
	  	{"role": "admin"}
	  ],  
	  "target": 
	  [
	  	{"project.id": "$(subject.project.id)"},
	  	{"role": "member"}
	  ]  
	}
````
	
5. `james@mirriad` can do anything to named folders under `/PROJECT_C`
````	
	"subject:james@mirriad" : 
	{	
		"action" : [],  
		"target": 
  		[
  			{"name": "/PROJECT_C/*"}
 		 ]	  
	}	
````
6. `admin@imperial` can transcode anything
````
	"action:transcode" : 
	{
	  "subject": 
	  [
	  	{"org":"imperial college"},
		{"role":"admin"}
	  ],  
	  "target":  []  
	}
````

## 4. Prolog Evaluation

A standalone Prolog web server will handle incoming JSON. 

_This isn't necessarily the best way to do it; could alternatively wrap up the Prolog engine in e.g. Java for REST access._ 


## 5. Capabilities

The rules define user constraints such as **Cost**, **Time**. Facts used by the engine are attributes of the system:

	Hardware: performance prediction, storage capacity, gpu, speed, operating system, quota limits...
	Service: availability

Prolog engine will evaluate using these constraints and return a set of options.

