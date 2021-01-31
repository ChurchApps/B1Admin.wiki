This roadmap is a starting point for defining direction.  It'll undoubtedly change and there will be smaller needs discovered along the way that aren't directly tied to this roadmap.


# 1.0 - Stabilized People/Groups/Attendance/Finances
The goal here is to launch a minimally viable product and get the first handful of churches on board in production.  Most likely once not currently using any form of church management software.

* Fix any outstanding bugs in these areas
* Get automated tests in good shape and figure out a means for them to automatically run on a regular basis.  I believe this can be done with the cypress open source plan. https://www.cypress.io/oss-plan/
* Find a way to load test wll.  Ideally with the same cypress scripts.
* Make sure churches can produce the printable reports they need to feel comfortable moving to an online system.

# 1.1 Covid measures
Everyone needing to touch the same tablet to checkin is a bit problematic at the moment. The goal is to enable touchless checkin and provide a platform for future mobile features for the congregation.

* Develop a React Native app for both iOS and Android to allow people to check in from their phones
* It needs to still print labels to a nearby printer.  Likely using push notifications to the tablet associated with the printer.

# 1.2 - Ease of migration
Provide a clear path for more churches to come online without needing direct support from LCS.

* Provide a very easy way to quickly get to an interactive demo of the system and play around with it.
* Make sure the import/export system is rock solid to provide easy means of making backups.
* Schedule regular backups to .zip files for every church monthly or weekly that are archived in the event of a major system problem, using the import/export functionality.
* Work on providing an easy means of self-hosting the entire system (Docker?) for churches who aren’t comfortable with their data being hosted externally..
* Build a conversion tool to easily import data from other ChMS systems to provide a transition path.  This will likely be a separate stand-alone app.  The focus initially should be on ChMS platforms used by smaller churches.

# 1.3 - Tasks, Forms and Workflows/Automations
The goal here is to provide a framework for church staff to assign and keep track of various tasks to make sure proper procedures are being followed and to enable them to better shepherd their members.

* Allow for the creation of stand alone forms (ex: potluck signup sheet)
* Add public facing page for each stand alone form so they can be filled out without being logged in.
* Create tasks that can be assigned to other staff members and volunteers.  These tasks can be associated with a person, group or form.
* Tasks can be re-assigned, snoozed, or have a status change (open, completed, unsuccessfully closed, etc)
* Tasks can be assigned to individuals or groups.
* Allow creation of workflows.  (A new visitor automatically creates a task to call and welcome them.  Closing that task may trigger a new one for the pastor to schedule a lunch with them, depending on the response)
* Create automated process to handle time based workflows such as snoozed items and follow ups after X days.
* It’d be nice if the automations could also be tied to other areas besides tasks.  For example remove a member from a group they haven’t attended in X days or deactivate a person who hasn’t attended in X years.

# 1.4 - Mobile giving.
Make it easy for members to give one time or on a recurring basis.

* CHUMS should not be involved in directly handling any funds.  The church will directly sign up with a payment platform like Stripe and CHUMS will integrate with that API.  The payment platform will charge a fee for this, but CHUMS will not.
* We need to research payment platforms to make sure the fees charged to churches are as low as possible and the setup is simple.
* The mobile app used for checkin in 1.1 should be expanded to support this via a second “tab”.
* Member should be able to choose if the gift goes into the general fund or any of the other public facing funds.
* Any recurring gifts the member sets up, they should also be able to edit or cancel on their own.
* Staff (with appropriate permissions) should also be able to create, edit or remove these gifts.



# Future ideas:
* Volunteer scheduling - Provide volunteer scheduling for group admins.  Update the mobile app to allow users to mark when they are available or not with automations to request different volunteers if not.  Add a means of viewing volunteer opportunities in the app and let people apply for those positions.
* Integration into other LCS platforms - Specifically StreamingLive and future website builder.  Update app to view bulletins, upcoming events, etc.