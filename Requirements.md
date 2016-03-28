Functionality
=============

* Calendar
* Users
	* Organizers
		* Privileged
			* Add events to calendar
			* Add tasks to events
			* Add other organizers
		* Non-privileged
	* Participants
		* Added by organizers along with contact info
		* Can customize own contact info (?)
* Events
	* Each event has associated tasks
* Track completion of tasks
* Track completion of events based on completion of its tasks
* Committees
	* Managed by organizers
* Email
	* Can be sent from and received by users/groups
		* *What's a group?*
	* Automatic email reminders for important dates/events
* Budget
	* Managed by organizer
* Reports
	* Budget
	* Calendar of events/tasks
	* Event details
		* Name
		* Location
		* Duration
		* Required tools/equipment
		* Handler/manager/chair
	* Task progress
* Forms
	* Registration
		* Name
		* Address
		* Phone number
		* Email address
		* Affiliation
		* No longer include:
			* CC
			* Charges
	* Budget
		* Expense
			* Location
			* Usage:
				* Hourly
				* Daily
				* All event
			* Food
			* Audio/video
		* Income
			* Registration fees
			* Fundraising
	* Sub-events
		* During actual event
		* Pre-events
		* Post-events
		* Fields:
			* Name
			* Type (pre, post, during)
			* Duration
			* Date/time
			* Location
	* Buttons on each form
		* Save
		* Cancel/Revert
		
Usability
=========

Reliability
===========

Performance
===========

Supportability
==============


```
Improve tab focus order
Ensure textbox placeholder text is erased when typing for ZIP code field
Support foreign phone numbers, extension, etc.
Enter should submit login form
For forms with Save and Close, Close should be Cancel
Add version control
Use Maven or similar
Discard does not close email form
Discard on email form is too close to Send button
Enter doesn't submit new committee dialog
Fix confusing member management for committe (what does plus button do at top?)
Fix duplicate accounts under User Management
Rename Participants to Users
Add validation for email address
Fix confusing sub-event system; event and sub-event terminology is inconsistent
Revise manual
Fix layout of dialogs
Home should bring user to Calendar page, not Event Details or Register for Event
```