## An example

### Application configuration

There's two main bits of configuration you'll need to provide

* Adding the extension to the content items to be sync'd
* Telling the sync service which types to be output in the update list. 

For the data model down below, the following configuration is defined



### Setting up the nodes in the sync

**Source system**

* Copy the "System Identifier" from the `Settings->Syncro` tab. 
* Add a new member - this user should have read access to the content being sync'd
* Copy the "Token" for this user; you'll need to check the box 'Regenerate tokens' to create these the first time. 

**Receiving system**

* From the "Syncro Nodes" model admin section, create a new "Remote Syncro Node" 
* Add in the System ID and user token from before
* The Node URL is just the top level URL to the system, including hostname, minus the trailing slash




## Sample data model

```php

<?php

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


