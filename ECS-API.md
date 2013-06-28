### API endpoint

The API HTTP endpoint for all requests is **http://ECS_URL/__api/v1/*operation-name***

### Mandatory Parameters

All requests must include the following query parameters (whether POST or GET):

    site-id					# api key
    request-time			# request time
    signature				# SHA1 signature

The `request_time` must be UTC, using format `YYYY-MM-DDTHH:MM:SS`

The operation must be specified as part of the HTTP endpoint.

### Signing Requests

To sign a request, concatenate values of the first three parameters with API password and hash with SHA1. Concatenation of values should be without any delimiters, and should be in this order:

    operation api_key password request_time

Supplied time in `request_time` parameter must be within 2 minutes of the server time, otherwise the request will fail.

The robust way to send requests is to request the server time before signing and issuing each API operation.

### Allowed HTTP Status Codes

The receiving system authenticates the request, executes the operation and responds with the following HTTP status codes:

* `200 OK` for successfully authenticated and executed operations,
* `403 Forbidden` for requests it cannot authenticate,
* `404 Not found` if the operation cannot find the requested object,
* `500 Error` if the operation is authenticated but cannot execute for any other reason.

It is up to the initiating system to implement the logging, retry, and error handling logic.

### Operation Scope

Most operations execute within a specific community scope. The scope is always a rooted ECS community uri, in the format `/parent_community/community_name`. If no scope is specified, it will default to the root community scope, `/`.

The community to execute is specified either as the parameter `scope`, or alternatively as part of the endpoint URL, in the same manner as end-user web requests specify the community: **http://ECS_URL/scope/___api/v1/operation-name**

The parameter `scope` takes precedence over the scope specified as part of the endpoint URI.


For example, to add an existing member with id `31ac2228e` to community /distribution/africa, one would issue the following signed request:

	http://ECS_URL/distribution/africa/__api/v1/add-member?id=31ac2228e&request-time=...

Operations
----------

### time

Returns current server time in UTC. No signature required

The returned string is in the same format as the `server-time` parameter required for all signed operations.

### echo

Dumps all headers from the request. No signature required.

This is a convenience operation used during development and debugging.

The response always contains the header `X-ECS-AuthSucceeded` which can take values `yes` or `no`. It returns yes if the request is properly signed and successfully authenticated. If not signature is included, or if the server could not authenticate the signature, the value is `no`.

#### Parameters

	fields		# a comma separated list of headers to return
	postonly	# return only the contents of Request.Forms

### add-member 

Add an existing user to a community.

#### Parameters

	id				# user's ID
	email			# user's email
	scope			# Community to add the member to

	role			# member's desired role in the community: acceptable values are `Leader` or `Member`
					# If not specified, defaults to `Member`

Either one of {`id`, `email`} are mandatory, as is `scope`. As noted, scope can either be specified as a parameter, or form the root of the HTTP endpoint URI.

### remove-member

Remove a member from a community

#### Parameters

	id				# user's ID
	email			# user's email
	scope			# Community to remove the member from
	
Either one of {`id`, `email`} are mandatory, as is `scope`. As noted, scope can either be specified as a parameter, or form the root of the HTTP endpoint URI.

### create-user-profile

Creates new profile and assigns it to a specified community.

#### Parameters

The following parameters are accepted

	email			 
	scope			# name of the community to add the user to

	firstName		
	lastName
	country			# Two-letter ISO 3166-2 country code
	organization	
	position
	tel
	fax
	password		# user's desired password
	role			# desired member's role: acceptable values are `Leader` or `Member`
					# If not specified, defaults to `Member`
 

If a password is not specified, a random password is assigned and a user will need to set it through 'Set new password' link on the login page. Alternatively a password reset token can be sent to the user through `reset-password` api call.

If a profile with the same email already exists, the operation will fail with status `500`.

The only mandatory parameters are `email` and `scope`.

### update-user-profile

Update user profile data. Specify the user by ID or Email address. All other parameters are optional. Properties not explicitly specified will not be changed.

#### Parameters

	id				# Update user with this ID

	firstName		
	lastName
	email			# If id is not provided, the system will try to find the user with this email address
	country			# Two-letter ISO 3166-2 country code
	organization	
	position
	tel
	fax
	password		

### delete-user-profile

Delete user profile from all communities and remove it from the database.

The operation requires top-level api permissions.

#### Parameters

	id				# Delete user with specified ID

### list-members

List all active members in a community.

The response is `text/plain`, with each line represented by a triplet `id|email|displayName`. Lines are separated with `crlf`.

#### Parameters

	scope			# community to return the member list for

### look-up-member-by-email

Find member's `id` from email address.

The operation returns member's `id` or status `404` if a profile with a specified address does not exist.

#### Parameters

	email			# email to look up

### create-community

Create new community.

#### Parameters

	name			# Community name
	email			# community email
	displayname		# The human-friendly community name
        leader                  # Email address or id for the new community's leader

The `name` should only contain characters a-z and numbers, should not start with a number. Email address is usually formed as `name` + site's default email domain. `email` and `leader` parameter are mandatory. 

### reset-password

Sent a password reset token to a user at specified email address.

#### Parameters

	email			# email address to send the token to

Returns json object with password reset token issued.

### import-message

Imports a message into Discussions archive, without sending an email to members.

#### Parameters

    Subject                             # message subject; mandatory
    Text                                # message text - will be stored literally, without any further processing; mandatory
    CreatorEmail                        # email address of the original message creator
                                        # the system will try to look up an existing member by the email address provided
    CreatorDisplayName                  # creator display name - will be used only if the member profile with CreatorEmail does not exist
    ThreadId                            # optional thread Id to associate the message with.
                                        # if not provided, the message will be added to the most recent thread with the same subject
                                        # or a new thread will be created
    CreatedOn                           # message creation date in ISO8601 format: YYYY-MM-DDTHH:MM:SS - the date is assumed to be UTC
                                        # if this parameter value is not specified, or is invalid, creation date will be set to current date and time 

Returns a json object with the ID of the newly inserted message, the ID of the thread it belongs to, creator ID, and the creation date assigned to the message.

### list-threads

List all discussion threads in a community.

**NOTE: Message text is not sanitized, and might contain sensitive information such as users' email addresses or other details. Never, ever, expose the content of the message to the open internet. Authors of messages believed that the community is protected and the content was shared only with their fellow community members.**

The operation supports paging for improved performance.

#### Parameters

    Page                                # page number to display; defaults to 1
    PageSize                            # number of results per page; defaults to 50
    SortOrder                           # ASC or DESC sort order; defaults to DESC
    SortField                           # Field to use to sort results. Defaults to 'LastModified'
                                        # Possible values are: LastModified, CreatedOn, DisplayName

Returns a json object with a list of all threads. Each object contains the full text of the latest message in the thread. For threads with more than one message, use the value of `ShortUri` field to pull a complete list of messages with `read-thread` command.

`ShortUri` values in properties can be used to render a short link to a resource in the form `https://site-url/?shortUri` (that is, shortUri as a parameter name, without value).

    {
        "ItemCount": 10,
        "TotalItemCount": 31,
        "Page": 1,
        "PageSize": 10,
        "SortField": "LastChange",
        "SortOrder": "DESC",
        "Threads": [
            {
                "ShortUri": "...",
                "DisplayName": "...",
                "ParentCommunityShortUri": "...",
                "LatestMessageShortUri": "...",
                "LatestMessageText": "...",
                "LatestMessageCreatorDisplayName": "...",
                "LatestMessageCreatorShortUri": "...",
                "LastChange": "2011-04-08T17:07:28.5530000Z",
                "CreatedOn": "2011-04-08T17:07:28.5530000Z",
                "MessageCount": 1,
                "MessageShortUriList": "...",
                "ContributorList": "..."
            },
            ...
           ]
    }
### read-thread

Read all messages in a single thread.

**NOTE: Message text is not sanitized, and might contain sensitive information such as users' email addresses or other details. Never, ever, expose the content of the message to the open internet. Authors of messages believed that the community is protected and the content was shared only with their fellow community members.** 

The operation supports paging for improved performance.

#### Parameters

    Thread                              # use ShortUri value from a result obtained by running list-threads
    Page                                # page to display; defaults to 1
    PageSize                            # number of results per page; defaults to 50
    SortOrder                           # ASC or DESC sort order; defaults to DESC
    SortField                           # possible values are: LastModified, CreatedOn, DisplayName; defaults to 'LastModified'

Returns a json object with a list of messages in the thread. Message text is not processed in any way, and might contain original carriage returns (`\n`).

    {
        "ItemCount": 10,
        "TotalItemCount": 15,
        "Page": 1,
        "PageSize": 10,
        "SortField": "LastChange",
        "SortOrder": "DESC",
        "Messages": [
            {
                "MessageID": "...",
                "ShortUri": "...",
                "DisplayName": "...",
                "Text": "..",
                "CreatorDisplayName": "...",
                "CreatorShortUri": "...",
                "Created": "2011-03-14T01:42:41.6770000Z",
                "OrdinalNumber": 1
            }
         ]
    }

### list-recent-contributions

List recent discussions and resources. Behaves the same as the list of recent items on the community homepage.

#### Parameters

    include                # comma-separated list of list names to return
                           # valid values are 'discussions' and 'resources'
                           # if omitted, the result includes both discussions and resources
      
    max                    # maximum number of items per list to return; defaults to 10
    
Returns a json object with one or two lists of recent resources. The lists are **always** sorted in descending order of last modification.

`ShortUri` values in properties can be used to render a short link to a resource in the form `https://site-url/?shortUri` (that is, shortUri as a parameter name, without value).

    {
       ItemCount:20,
       SortOrder:"DESC",
       SortField:"LastChange",
       Discussions:[
          {
             ShortUri:"...",
             DisplayName:"...",
             ParentCommunityShortUri:"...",
             LatestMessageShortUri:"...",
             LatestMessageText:"... ",
             LatestMessageCreatorDisplayName:"...",
             LatestMessageCreatorShortUri:"...",
             LastChange:"2011-04-08T17:07:28.5530000Z",
             CreatedOn:"2011-04-08T17:07:28.5530000Z",
             MessageCount:1,
             MessageShortUriList:"Contributor1ShortUri,Contributor2ShortUri,Contributor3ShortUri",
             ContributorList:"Contributor1DisplayName|Contributor2DisplayName|Contributor3DisplayName|..."
          }
       ],
       Resources:[
          {
             DisplayName:"...",
             ContentType:"document",
             ShortUri:"...",
             MediaType:"application/msword",
             Size:830464,
             Created:"2011-10-26T19:48:33.3800000Z"
          }
       ]
    }


### search

Search community.

**NOTE: Text in search results is not sanitized, and might contain sensitive information such as users' email addresses or other details. Never, ever, expose the content of the message to the open internet. Authors of messages believed that the community is protected and the content was shared only with their fellow community members.** 

#### Parameters

    q                         # search query, url encoded
    Page                      # result page to return
    PageSize                  # maximum items per page
    
Returns a json object containing an array of search results:
    
    {
        ItemCount: 74,
        TotalItemCount: 74,
        Page: 1,
        PageSize: 10000,
        SortField: "LastChange",
        SortOrder: "ASC",
        Messages: [{
            ShortUri: "...",
            DisplayName: "...",
            Text: "...",
            Meta: {
                ContentType: "discussion",
                Creator: "...",
                CreatorShortUri: "...",
                CreatedOn: "2008-10-27T07:40:00.2030000Z",
                HasAttachment: false
            }
        },
        ...
        ]
    }