# Message Service
### Allowing Users to communicate.

As an administrator of your new site, you will no doubt want to communicate with users and they with you, this can now be done internally as we have rolled out the message service. Here is how it works:

* User profile is created using the registration process.
* User clicks on the write message button on the left sidebar options, and is directed to the compose message page.
* User selects recipient by selecting the name from the drop down, typing the subject line, a message no longer than 100 characters long (less is better).
* User types mail message which has a max capacity of 1000 characters. 
* User clicks send message. If successful the user will be directed back to the dashboard landing page. If unsuccessful the user will be given an error and will have to start over again.

### To review messages that have been sent:

* The user on logging in, or selecting options or anything on the site, will pull a new check of the messages available and the unread ones will be counted and the badge next to the Read Messages button will indicate the number of unread messages in the logged in users inbox. 
* Unread messages will have a bold subject line, as well as being light blue in background color, Read messages will have un-bolded font and will be a grayish color. 
* The newest message will display if you have any messages, but will still have to be clicked to confirm that it has been read. 
* If you do not have any new messages a display will show indicating that there are no mail messages received yet.

You have one of the following three options to select with the message that you have selected:
* Reply - Opens the reply to message box and you can edit the message subject and enter text in the body, but the same limits exists for the replies that are given to the original message.
* Delete Message - Flags the message as deleted by the user. This doesn't actually remove the message from the server, but instead flags it, and filters the message from your list. We will cover the administration of the messages in a moment.
* Mark Spam -  Flags message as spam, like with deleted messages it is not yet been removed from the server, it does filter the message out of your message list, this action is not typically reversible... USE CAUTION.

### Administer Messages
Only an admin can undo the deleted message flag. Server admins can manually remove the spam flag, But it is not part of the code, and likely will not be. At the whim of the admin, per their schedule a purge of spam messages, deleted messages, or both, once done this action actually deletes and removes the message from the server permanently.

To access this option, you must have role as an administrator, select the Message Purge Que button in the admin options. You will then be directed to the message administration window. You will have three options, Purge Spam, Purge Deleted, and Undelete Selected Message, which will only work when there are messages flagged for deletion, there will be a drop-down selector for which message you wish to delete. Select the message and click the button, the flag will be removed and the count badge on the Purge Deleted button will decrease. Both the Purge Spam and Deleted will have the badge counters to indicate how many messages will be dropped from the server. 