Notifications on activity:

### @NewButton
  activities added : 
* users following any of the tags of new button, inside the defined radius. (also is added to daily email outbox)
* owner of button

### @NewPost
  activities added : 
* users which are following the button (also is added to daily email outbox)
* owner of button

### @NewPostComment
  activities added : 
* on mention on comment
* the author of the comment

  mails sent:
* on mention on comment

### @DeleteButton
  activities added : 
* owner of button

### @NewFollowingButton
  activities added : 
* user following a button

### @NewFollowedButton
  activities added : 
* owner of button

### @RenewButton
  activities added : 
* 

### @ExpiredButton
  activities added : 
* owner of button

## Mails:

### Direct mails: 
* on first signup
* on recovering account
* on mention on post comment (@NewPostComment)

### Daily resume emails:
* @NewButton if button has any tag that any user is following
* @NewPost any user that is following the button
