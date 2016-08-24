## An example

### Application configuration

There's two main bits of configuration you'll need to provide

* Adding the extension to the content items to be sync'd
* Telling the sync service which types to be output in the update list. 

For the data model down below, the following configuration is defined

```yml
Team:
  extensions:
    - SyncroableExtension
Player:
  extensions:
    - SyncroableExtension
    
Injector:
  SyncrotronService:
    properties: 
      syncListTypes: 
        - Team
        - Player

```



### Setting up the nodes in the sync

**Source system**

* Copy the "System Identifier" from the `Settings->Syncro` tab. 
* Add a new member - this user should have read access to the content being sync'd
* Copy the "Token" for this user; you'll need to check the box 'Regenerate tokens' to create these the first time. 

**Receiving system**

* From the "Syncro Nodes" model admin section, create a new "Remote Syncro Node" 
* Add in the System ID and user token from before
* The Node URL is just the top level URL to the system, including hostname, minus the trailing slash

### Testing the change source output

* Login to the 'source' system
* Make sure to create some sample data - a couple of teams, a few players on each team
* Open /jsonservice/syncrotron/listUpdates?since=2016-08-01&system=123

The response data should be a list of JSON objects representing the actual Data Objects, but also the relationships between those objects. (see JSON output below)


### Running the sync

* From the _receiving_ system, open a remote sync node and hit the 'sync' button to ensure a syncronisation happens. You can manually set the 'last sync date' to somewhere in the past if you want to re-run things to ensure they load properly
* For constant sync in the background, add the queuedjobs module, and create the "SyncrotronJob", which will perform a sync every 5 minutes. 


## Common gotchas

* If you run a sync and nothing comes across, make sure your system identifiers are different! You may need to reset it in the DB to '' (it'll regenerate when you save the Settings again). This typically happens in test systems where a DB has been copied
* Make sure the user token you're using has read access to the sync'd data objects



## Sample data model

```php


/**
 * @author marcus
 */
class Player extends DataObject
{
    private static $db = array(
        'Name'      => 'Varchar(128)',
        'Number'    => 'Int',
    );
    
    private static $has_one = array(
        'CurrentTeam'       => 'Team',
    );
    
    private static $many_many = array(
        'PastTeams'     => 'Team',
    );
}

class Team extends DataObject 
{
    private static $db = array(
        'Name'      => 'Varchar(128)',
        'City'      => 'Varchar(128)',
    );
    
    private static $has_many = array(
        'Players'       => 'Player',
    );
}


/**
 * @author marcus
 */
class TeamAdmin extends ModelAdmin
{
    private static $menu_title = 'Teams';
    private static $url_segment = 'teams';
    private static $managed_models = array('Team', 'Player');
}


```




## Sample data response

```json
{
   "response":[
      {
         "Name":"Geelong Cats",
         "City":"Geelong",
         "MasterNode":"94c86118-bc34-4536-acb2-5f017e641334",
         "ContentID":"42fe15a8-6752-42ce-b4c7-8579a27dd3c1",
         "CreatedUTC":"2016-08-24 01:30:07",
         "LastEditedUTC":"2016-08-24 01:30:07",
         "UpdatedUTC":"2016-08-24 01:30:07",
         "OriginalID":1,
         "has_one":[

         ],
         "many_many":[

         ],
         "ClassName":"Team"
      },
      {
         "Name":"Melbourne Demons",
         "City":"Melbourne",
         "MasterNode":"94c86118-bc34-4536-acb2-5f017e641334",
         "ContentID":"2d7475ff-dc3d-4f18-8b60-bc57ad2158ee",
         "CreatedUTC":"2016-08-24 01:33:34",
         "LastEditedUTC":"2016-08-24 01:33:34",
         "UpdatedUTC":"2016-08-24 01:33:34",
         "OriginalID":2,
         "has_one":[

         ],
         "many_many":[

         ],
         "ClassName":"Team"
      },
      {
         "Name":"Greater Western Sydney Giants",
         "City":"Sydney",
         "MasterNode":"94c86118-bc34-4536-acb2-5f017e641334",
         "ContentID":"865b165a-e385-4b26-a28b-d189aad840c4",
         "CreatedUTC":"2016-08-24 01:34:03",
         "LastEditedUTC":"2016-08-24 01:34:03",
         "UpdatedUTC":"2016-08-24 01:34:03",
         "OriginalID":3,
         "has_one":[

         ],
         "many_many":[

         ],
         "ClassName":"Team"
      },
      {
         "Name":"James Bartel",
         "Number":3,
         "MasterNode":"94c86118-bc34-4536-acb2-5f017e641334",
         "ContentID":"0c6f139e-77ef-4992-b268-05f4a027b33a",
         "CreatedUTC":"2016-08-24 01:33:13",
         "LastEditedUTC":"2016-08-24 01:33:13",
         "UpdatedUTC":"2016-08-24 01:33:13",
         "OriginalID":1,
         "ClassName":"Player"
      },
      {
         "Name":"Jack Watts",
         "Number":4,
         "MasterNode":"94c86118-bc34-4536-acb2-5f017e641334",
         "ContentID":"61d468d7-710b-47f3-b3a1-624e284cf114",
         "CreatedUTC":"2016-08-24 01:33:45",
         "LastEditedUTC":"2016-08-24 01:33:46",
         "UpdatedUTC":"2016-08-24 01:33:46",
         "OriginalID":2,
         "ClassName":"Player"
      },
      {
         "Name":"Steve Johnson",
         "Number":17,
         "MasterNode":"94c86118-bc34-4536-acb2-5f017e641334",
         "ContentID":"015de468-d79c-40df-82a6-d3020cdab0e8",
         "CreatedUTC":"2016-08-24 01:34:25",
         "LastEditedUTC":"2016-08-24 01:34:25",
         "UpdatedUTC":"2016-08-24 01:34:25",
         "OriginalID":3,
         "ClassName":"Player"
      },
      {
         "SYNCROREL":true,
         "Type":"Team",
         "ContentID":"42fe15a8-6752-42ce-b4c7-8579a27dd3c1",
         "MasterNode":"94c86118-bc34-4536-acb2-5f017e641334"
      },
      {
         "SYNCROREL":true,
         "Type":"Team",
         "ContentID":"2d7475ff-dc3d-4f18-8b60-bc57ad2158ee",
         "MasterNode":"94c86118-bc34-4536-acb2-5f017e641334"
      },
      {
         "SYNCROREL":true,
         "Type":"Team",
         "ContentID":"865b165a-e385-4b26-a28b-d189aad840c4",
         "MasterNode":"94c86118-bc34-4536-acb2-5f017e641334"
      },
      {
         "SYNCROREL":true,
         "Type":"Player",
         "ContentID":"0c6f139e-77ef-4992-b268-05f4a027b33a",
         "MasterNode":"94c86118-bc34-4536-acb2-5f017e641334",
         "has_one":{
            "CurrentTeam":{
               "ContentID":"42fe15a8-6752-42ce-b4c7-8579a27dd3c1",
               "Type":"Team"
            }
         },
         "many_many":{
            "PastTeams":[

            ]
         }
      },
      {
         "SYNCROREL":true,
         "Type":"Player",
         "ContentID":"61d468d7-710b-47f3-b3a1-624e284cf114",
         "MasterNode":"94c86118-bc34-4536-acb2-5f017e641334",
         "has_one":{
            "CurrentTeam":{
               "ContentID":"2d7475ff-dc3d-4f18-8b60-bc57ad2158ee",
               "Type":"Team"
            }
         },
         "many_many":{
            "PastTeams":[

            ]
         }
      },
      {
         "SYNCROREL":true,
         "Type":"Player",
         "ContentID":"015de468-d79c-40df-82a6-d3020cdab0e8",
         "MasterNode":"94c86118-bc34-4536-acb2-5f017e641334",
         "has_one":{
            "CurrentTeam":{
               "ContentID":"865b165a-e385-4b26-a28b-d189aad840c4",
               "Type":"Team"
            }
         },
         "many_many":{
            "PastTeams":[
               {
                  "ContentID":"42fe15a8-6752-42ce-b4c7-8579a27dd3c1",
                  "Type":"Team"
               }
            ]
         }
      }
   ]
}
```
