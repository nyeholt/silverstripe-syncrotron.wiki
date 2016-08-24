h2. An example

h3. Setting up the nodes in the sync



**Source system**

* Copy the "System Identifier" from the `Settings->Syncro` tab. 
* Add a new member - this user should have read access to the content being sync'd
* Copy the "Token" for this user; you'll need to check the box 'Regenerate tokens' to create these the first time. 

**Receiving system**

* From the "Syncro Nodes" model admin section, create a new "Remote Syncro Node" 
* Add in the System ID and user token from before
* The Node URL is just the top level URL to the system, including hostname, minus the trailing slash


