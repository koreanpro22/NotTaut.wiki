# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the landing page.
      * So that I can easily log out to keep my information secure.

## Workspaces

### Create Workspaces

* As a logged in user, I want to be able to create new workspaces.
  * When I'm on the `/new-workspace` page:
    * I can write and submit a new workspace.

### Viewing Workspaces

* As a member of the workspace, I want to be able to view all different workspaces, channels, threads, and messages the user is in.
  * When I'm on a single workspace:
    * I can view all channels and direct messages with their respective messages in each.

### Updating Workspaces

* As the owner of the workspace, I want to be able to edit a workspace through a modal
  * When I'm on any page:
    * I can click "Edit" to make permanent changes to workspace I own.
      * So that I can update and changes made.

### Deleting Workspaces

* As the owner of the workspace, I want to be able to delete my Workspace by clicking a Delete button associated with the channels, threads, and messages in the workspace
  * When I'm on any page:
    * I can click "Delete" to permanently delete a workspace.
      * So that when the workspace is no longer needed, it can be deleted

## Channels

### Create Channels

* As the owner of the workspace, I want to be able to create new channels.
  * When I'm on the `/new-channel` page:
    * I can write and submit a new channel.

### Viewing Channels

* As a member of the channel, I want to be able to view all messages and threads in the channel.
  * When I'm on a single channel:
    * I can view all messages and threads in the channel.

### Updating Channels

* As the owner of the workspace, I want to be able to edit a workspace through a modal
  * When I'm on a single channel:
    * I can click "Edit" to make permanent changes to channel.
      * So that I can update and changes made.
        * Also add any member to the channel

### Deleting Channels

* As the owner of the workspace, I want to be able to delete a channel by clicking a Delete button associated with the threads and messages in the channel
  * When I'm on a single channel:
    * I can click "Delete" to permanently delete a channel.
      * So that when the channel is no longer needed, it can be deleted