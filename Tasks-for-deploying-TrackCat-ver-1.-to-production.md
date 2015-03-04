Draft by Anuschka
#The list includes tasks for deploying TrackCat to the web:
- Decide which issues from github we want to promote in the first release and mark the remaining ones for release 2 
- Determine a freeze date for PRs
- Test test test TrackCat for possible bugs
- Prepare TrackCat for deploying (http://www.djangobook.com/en/2.0/chapter12.html)
- Find out where are we deploying it (spare Apache virtual machine with Python support?)
- Deploy application and database
- Register domain name (TrackCat.com is taken but TrackCatz.com is still available) -> 10USD/year
- Change DNS 
- Test some more
- Celebrate

***
by Mojcas
# Adding UserProfile automatically, but not displaying on member page, permissions of users to add project, task need to be granted:
- Limited logged in user with NEW KITTEN activity status to not to be displayed on CodeCatz members page, but still can edit own user profile to set first name, last name, picture, bio...
- Removed activity status from the user profile update form; only Django admin can change activity status
- Added checkes for permissions of the user; only Django admin can set permissions for user
- Later: we could set permissions automatically, when activity status changes
- Check PR: https://github.com/CodeCatz/TrackCat/pull/221

***
Livia
# Finish the Issues: 

- [201 Add to the project detail page a list of tasks for that project](https://github.com/CodeCatz/TrackCat/issues/201)
- [Add a delete functionality to the Tasks]
(https://github.com/CodeCatz/TrackCat/issues/200)
- [239 Add to the project detail page a list of members on the project]
(https://github.com/CodeCatz/TrackCat/issues/239)
- [Fix the div structure of the Events and Members page to be the same as the other pages]
(https://github.com/CodeCatz/TrackCat/issues/240)