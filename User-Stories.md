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
* If I click yes, I should be redirected to the next server in my list. If I have no other servers I should be shown my private server.

# Channels within Servers

## Create
* As a server owner/admin:
  * I should see a plus sign at the top of my channels list
  * If I click the plus sign a new channel text box should appear at the top of my channel
  * There should be a submit button that when clicked will place the channel at the bottom of the channels list
  * I should be able to input a Chanel Name as long as its length is at least 3 characters

## Read
* As a logged in user:
  * I want to have a list of channels in my server on the left side of the screen at all times
  * I should see post from the current channel on the right side of my screen
  * If I click on a different channel I should be redirected to that channels webpage

## Update
* As a logged in user:
  * I should see a edit symbol next to the name of my channel only if I am an admin/owner
  * When I click the edit symbol a check mark replaces the edit symbol for submit
  * There should be an "X" symbol that if clicked cancels and resets name to its unaltered value

## Delete
* As a logged in user:
  * I should see a trash can symbol next to the edit button only if I am an admin/owner
  * When I hover over the trash can the word "delete" should be displayed
    * Upon clicking the trash can symbol I should be prompted with a confirmation form modal
      * If I click submit button, I expect to be shown confirmation of my successful deletion
      * If an error occurs I would like to see "Can not delete channel" displayed on the form
      * If submit is successful, I should be rerouted to my server homepage
  * If I click cancel button, I should return to server homepage

# Messages

## Create
* As a logged in user:
  * I should be able to type in a text box that remains at the bottom of my messages page
  * If I press enter my message should be displayed at the bottom of the channel
  * I should see a "+" symbol that allows me to add a photo to my message

## Read
* As a logged in user:
  * I should see the date and time of all messages in a channel
  * I should see the username and avatar of the message sender
  * If I click on the avatar or username of the message sender I should be redirected to the users page
  * I should have a scroll bar that allows me to scroll through messages

## Update
* As a logged in user: 
  * I should see a pencil button/symbol only when hovering on a message I sent
    * If I hover on the pencil the I should see a popup tag displaying "edit"
  * If I click on the pencil I should be able to edit my message in its current place
    * I should be able to press enter to submit my changes to my message
      * If I make any changes I should have "(edited)" added the end of the message
    * I should be able to press my esc key to cancel my edit

## Delete
* As a logged in user:
  * I should see a trash can symbol only when hovering on a message I sent
    * If I hover on the trash can symbol I should see a popup tag displaying "delete"
  * If I click on the trash can I should be prompted with a confirmation form modal
    * If I click submit button my message should no longer be displayed in the channel
    * If I click cancel button my message should still be displayed in the channel

# Messaging via Private Server

## Create
* When on a users page I should see an option to send them a private message
  * If I have not messaged this user a new channel should be created in my private message server
  * If I have messaged this user I should be directed to the existing channel
* I should be able to type in a text box that remains at the bottom of my messages page
* If I press enter my message should be displayed at the bottom of the private message channel
* I should see a "+" symbol that allows me to add a photo to my message

## Read
* As a logged in user, I should be able to navigate to my direct messages by clicking a button in my top left corner
  * I should see a list of users that I have messaged on the left side of my screen
  * I should see the username and avatar for a user that I have a private chat channel with
* I should be directed to the private channel when clicking from the list of users
* I want to be able to see the time another user sent me a message if I hover on it
* If I receive a message with an image I want it to be rendered in the private server channel


## Delete
* I should see a trash can when I hover over a message that I sent
* If I click on the trash can I should be prompted with a confirmation form modal asking to delete my message
  * If I confirm delete my message should no longer be displayed in the private servers channel
  * If I click cancel then the modal should close
* If I hover on a user in my chat channel I should see a trash can
  * If I click on that trash can I should be able to delete the existing private channel
* If I click on the trash can I should be prompted with a confirmation form modal asking to delete my message
  * If I confirm delete the user should no longer be displayed in my list
  * If I click cancel then the modal should close








   
