###How to use the Trello API with Tasks Manager?

The _Tasks_ module works with the Trello API.
If the right environment variables are set then when a task changes its status the task in the Trello Board will also change.

This is how the `TasksController` manages those credentials.

```php
class TasksController extends Controller{

	function __construct() {
        $this->key              = env('TRELLO_KEY');
        $this->token            = env('TRELLO_TOKEN');
        $this->requests_list    = env('TRELLO_REQUESTS_LIST');
        $this->leadproject_list = env('TRELLO_LEADPROJECT_LIST');
        $this->itchief_list     = env('TRELLO_ITCHIEF-LIST');
        $this->developers_list  = env('TRELLO_DEVELOPER_LIST');
        $this->completed_list   = env('TRELLO_COMPLETED');
    }
```

###Trello Credentials

_Taks Manager_ needs your Trello credentials to perform the actions in your board. The `.env` file should be filled with the following values:

```php
TRELLO_KEY=
TRELLO_TOKEN=
```

If you're not a Trello user you can sign up for an account.

You can get your credentials from:

[https://trello.com/app-key](https://trello.com/app-key)

`TRELLO_KEY`
![alt tag](https://dl.dropbox.com/s/41hbvt84b2vajoo/trello-api-key.png?dl=0)

`TRELLO_TOKEN`
![alt tag](https://dl.dropbox.com/s/lr653hbzvf6f532/trello-api-token.png?dl=0)

![alt tag](https://dl.dropbox.com/s/805ysiixrj78szf/trello-api-response-token.png?dl=0)


###Trello Board

Create a board for the `Tasks` module. This board should have 5 lists:

* Request
* Approved by Lead Project
* Authorized by IT Chief
* Assigned
* Completed

![alt tag](https://dl.dropbox.com/s/mn293s463ez13es/trello-board.png?dl=0)


###Trello Board Lists IDs

Once you've created the board for the `Tasks` module you need the id of every list in it.
You can get the `list_id` of every list in the board by getting first the `board_id`.


First you need to know your `user_name` from your Trello account:

Go to the _Profile_ section in Trello to get your `user_name`

![alt tag](https://dl.dropbox.com/s/ku0pkthzqmt01fm/trello-user-profile.png?dl=0)


GET [/1/members/username method](https://developers.trello.com/advanced-reference/board#get-1-boards-board-id-lists) from the Trello API .

Example:

(Change the values of the `user_name`, `key` and `token`_)

https://api.trello.com/1/members/armentamoises?fields=username%2CfullName%2Curl&boards=all&board_fields=name&organizations=all&organization_fields=displayName&key=1234567890ABC&token=1234567890ABCDEFGHIJKLMNOPQRSTUVWXYZ

*Note:* `key` and `token` parameters are required to get private boards.



Response:

```php
{
	id: "ABC1234567890",
	username: "armentamoises",
	fullName: "Moises Armenta",
	url: "https://trello.com/armentamoises",
	organizations: [ ],
	boards: [
		{
			name: "Tasks Manager",
			id: "XYZ0987654321"
		}
	]
}
```

*Note:*
Use this method to get the Trello `user_id` for every member of your developers team in order to be able to assign tasks to them as developer or supervisor.

The response shows information about the user, according to the parameters sent you can also get their public boards. Get the `board_id` of the board you created for the `Tasks` module.


GET [/1/boards/[board_id]/lists method](https://developers.trello.com/advanced-reference/board#get-1-boards-board-id-lists) from the Trello API .

Example:

(_Change the values of the `board_id`, `key` and `token`_)

https://api.trello.com/1/boards/XYZ0987654321?lists=open&list_fields=name&fields=name%2Cdesc&key=1234567890ABC&token=1234567890ABCDEFGHIJKLMNOPQRSTUVWXYZ

*Note:* `key` and `token` parameters are required to get private boards.

Response:

```php
{
	id: "XYZ0987654321",
	name: "Tasks Manager",
	desc: "",
	lists: [
		{
			id: "QWE0987654321",
			name: "Request"
		},
		{
			id: "ASD0987654321",
			name: "Approved by Lead Project"
		},
		{
			id: "ZXC0987654321",
			name: "Authorized by IT Chief"
		},
		{
			id: "POI0987654321",
			name: "Assigned"
		},
		{
			id: "MNB09876543215",
			name: "Completed"
		}
	]
}
```

Now you're ready to fill out the rest of the Trello evironment variables.

```php
TRELLO_REQUESTS_LIST=
TRELLO_LEADPROJECT_LIST=
TRELLO_ITCHIEF-LIST=
TRELLO_DEVELOPER_LIST=
TRELLO_COMPLETED=
```

Get the `user_id` for every member of your team and add the value to their record in the `users` table in the database.
