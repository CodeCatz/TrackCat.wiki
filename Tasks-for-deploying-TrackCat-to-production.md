The list includes tasks for deploying TrackCat to the web:

# Adding UserProfile automatically, but not displaying on member page, permissions of users to add project, task need to be granted:
- Limited logged in user with NEW KITTEN activity status to not to be displayed on CodeCatz members page, but still can edit own user profile to set first name, last name, picture, bio...
- Removed activity status from the user profile update form; only Django admin can change activity status
- Added checkes for permissions of the user; only Django admin can set permissions for user
- Later: we could set permissions automatically, when activity status changes
- Check PR: https://github.com/CodeCatz/TrackCat/pull/221