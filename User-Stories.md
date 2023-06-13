**If I am not logged in I want to be remain at the homepage**

# Servers

## Create 
* As a logged in user I would like to create my own Server
  * I should see a plus sign icon in my server nav bar
    * when I hover over the plus sign it should have a popup
      saying create server
    * when I click on the plus sign it should open a modal with
      the create server form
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
* If I click cancel, the modal should be closed 
* If I click delete, I should be redirected to the servers.

# Channels within Servers

## Create
* As a server owner:
  * I should see a create channel button under my channels list
  * If I click the button a new channel text box should appear
  * There should be a submit button that when clicked will place the channel at the bottom of the channels list
  * I should be able to input a Chanel Name as long as its length is at least 3 characters or more

## Read
* As a logged in user:
  * I want to have a list of channels in my server on the left side of the screen at all times
  * I should see post from the current channel on the right side of my screen
  * If I click on a different channel I should be redirected to that channels webpage

## Update
* As a server owner:
  * I should be able to right click on my channels next to pop up a edit button
  * When I click the edit button a preloaded form pops up so that I can edit my channel-name
  * There should be a cancel button that if clicked cancels and resets name to its unaltered value

## Delete
* As a server owner:
  * I should right click to popup a delete button on my channel
    * Upon clicking the delete button I should be prompted with a confirmation form modal
      * If I click submit button, I expect to be shown confirmation of my successful deletion
        * If submit is successful, I should be rerouted to my server homepage
  * If I click cancel button, I should return to server homepage

# Messages

## Create
* As a logged in user:
  * I should be able to type in a text box that remains at the bottom of my messages page
  * If I press enter my message should be displayed at the bottom of the channel
* Bonus
  * I should see a "+" symbol that allows me to add a photo to my message

## Read
* As a logged in user:
  * I should see the username and avatar of the message sender, and the message contents
  * I should have a scroll bar that allows me to scroll through messages if needed 

## Update
* As a logged in user: 
  * When hovering over a message that I sent an Edit button should popup
  * If I click on the button I should be able to edit my message in its current place
    * I should be able to press enter to submit my changes to my message
    * I should be able to press my esc key to cancel my edit

## Delete
* As a logged in user:
  * I should see a delete button only when hovering on a message I sent
  * If I click on the buttin I should be prompted with a window popup to confirm my choice
    * If I click ok button my message should no longer be displayed in the channel
    * If I click cancel button my message should still be displayed in the channel

# Messaging via Private Server

## Create
* As a logged in user:
  * When on a users dm server I should see an option to create channels with other users directly
    * If I have not messaged this user a new channel should be created in my private message server

## Read
* As a logged in user:
  * I should be able to navigate to my direct messages by clicking a button in my top left corner
    * I should see a list of channels with users that I have messaged on the left side of my screen
    * I should see a channel names after the user and I, but it can be changed if I would like
  * I should be directed to the private channel when clicking from the list of channels


## Delete
* As a logged in user:
  * If I want to delete a private channel in my dm server I can right click on the name of that channel and
    a delete button will popup
    * When I click that button a confirmation modal will popup in the same place and will ask if I want to cancel
or go through with deleting my channel








   
