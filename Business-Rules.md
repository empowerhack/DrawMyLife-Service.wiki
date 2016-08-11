# Contents
## 1. Questions to explore with DU and Team
## 2. Business rules gathered to __date__

**1. Questions to explore with DU and Team**

* Who can create a new organization?
* What info should we display on the Org page?
* Will users from the same Org share a login? Or should each individual within an Org have a login?
* Do all users need to be affiliated with an Org?
* Does a user have to be invited to join the service? Can they request to join (see GH issue #16)? (Define relationship between Org and individual)
* Does creation of login require an email address or any username?
* Which email addresses are permissable (e.g. Org domain only)
* Can we validate usernames?
* How many types of user are there e.g. Org admin, Contributor, Viewer/Visitor, Guest
* What privileges apply to each type of user e.g. read only; upload and edit own contributions; upload and edit contributions of others; what other limitations
* Can drawings only be updated by the user who uploaded them? Or do edit rights extend to users from the same Org (see issue #19)
* Are there any restrictions around upload file size and format?
* We currently have two types of status - pending and complete. Are there others? 
* Should pending posts definitely display on the home page?
* What is the minimum a user needs to do to create a post (at the moment it's add an image)
* Under what circumstances can users delete posts entirely? 
* What happens to deleted posts? Should we archive them?
* Can the same image be attached to more than one post? (How would we restrict this?)
* Are there any circumstances under which posts should display without name of user who uploaded?
* Confirm the data fields which are mandatory to user in order to complete post (post #49): currently - add image, add description, add subject matter, add mood, add country drawn in
* Should a user be deleted entirely? Or simply made inactive (issue #53)? Do we want to retain details of all users, active and inactive?
* Who decides which users are made inactive? (also issue #53) Is this automated (e.g. inactive for a period of time) or the result of a decision made by the org?
* Should drawings remain visible and editable even if the user who uploaded it is now inactive? (also issue #53)
* What are our main security considerations in terms of storing and sharing this data?


***

**2. Business rules gathered to date:**

(Note: Will number rules when we have a more comprehensive set. Include ID, name of rule, description of rule. Can also group rules into categories when defined, e.g. access, edit, security.)

* A user requires a login to access the Draw My Life upload portal. 

* A user must add an image (as a minimum) in order to create a new post. 

* All new posts (pending and complete) must display to other users once submitted.

* A user must complete all mandatory fields in order to complete the post (Issue #49).  
image  
description of drawing  
subject matter e.g. stage of journey  
mood rating  
country drawing was created in  

* A user can edit a post (including the image) as many times as they wish.

* If a user cancels a new post before creating it, the post will not appear to other users [assumption - not currently available]. _Relates to BR 'A post must have a status - pending or complete._'

* If a user cancels a new post before editing it, the edits will not appear to other users [currently available].

* A post must not be deleted if the user who uploaded it becomes inactive.

* A post must have a status - currently pending or complete.

