**If I am not logged in I want to be remain at the homepage**

# Servers

## Create 
* As a logged in user I would like to create my own Server
  * I should see a plus sign icon in my server nav bar
    * when I hover over the plus sign it should have a popup
      saying create server
    * when I click on the plus sign it should open a modal with
      the create server form
* In my create server form the create server button should be
  disabled if all required fields are empty
* If any errors, they should be displayed on the form


## Read
* As a logged in user I would like to view all the servers
  that I am a member of in my server nav bar by their avatar
  * if the server was created without an avatar it should have a
    default one
  * when I hover over any server it should have a popup with the
    name of the server

## Update
* As a logged in user who is an owner/admin I should see an edit button for my server
  * When I hover my edit button I should see a popup of the word "edit"
  * When I click on edit, it should open a modal with my create server form
* All values in modal should display current values of server
* My "create server" button should be renamed to "update server"
* If any errors, they should be displayed on the form

## Delete
* If I am the owner of a server, I should see a trash can symbol next to the edit button
  * When hovering over trash can I should see a popup with the word "delete"
  * Clicking on delete button prompts a confirmation modal
* If I click cancel, I should be redirected to my server
* If I click yes, I should be redirecected to the next server in my list. If I have no other servers I should be shown my private server.

# Channels within Servers

## Create
* I should see a plus sign at the top of my channels list
* If I click the plus sign a "Create Channel" form should pop up
* I should be able to input a Chanel Name as long as its length is more than 3 characters

## Read
* I want to have displayed channels within my current server
* I want to see post in my channels

## Update
* I should see a edit symbol next to the name of my channel only if I am an admin/owner
* When I click the edit symbol a check mark symbol replaces the edit symbol for submit
* There should be an "X" symbol that if clicked cancels and resets name to its unaltered value

## Delete
* I should see a trash can symbol next to the edit button only if I am an admin/owner
* When I hover over the trash can the word "delete" should be displayed
* Upon clicking the trash can symbol I should be prompted with a confirmation form modal
* If I click submit button, I expect to be shown confirmation of my successful deletion
  * If an error occurs I would like to see "Can not delete channel" displayed on the form
  * If submit is successful, I should be rerouted to my server homepage
* If I click cancel button, I should return to server homepage

# Messages

## Create
* If I am in a server, I want to be able to create a message in that servers channel

**Acceptance Criteria: I should be able to..**
* Send messages to a channel

## Read
* If I am in a server, I want to be able to view all messages in that servers channel

**Acceptance Criteria: I should be able to..**
* View messages in a channel

## Update 
* I want to be able to update any messages I sent in a channel

**Acceptance Criteria: I should be able to..**
* Edit messages that I sent in a channel

## Delete
* I want to be able to delete any messages I have sent in a channel

**Acceptance Criteria: I should be able to..**
* Delete a message
* Be prompted a confirmation modal prior to deletion
* Be given confirmation of deletion

# Messaging via Private Server

## Create
* I want to be able to send private messages to other users

**Acceptance Criteria: I should be able to..**
* Send direct messages to other users via private server

## Read
* I want to be able to read and receive messages from other users

**Acceptance Criteria: I should be able to..**
* Receive direct messages from other users

## Delete
* I would like to delete direct messages in my private server

**Acceptance Criteria: I should be able to..**
* Delete direct messages
* Be prompted a confirmation modal prior to deletion
* Be given confirmation of deletion






   
