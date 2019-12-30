**19 December**

Changed the data type of the Zip_Code__c field on Office_Location__c from text to number with a length of five. This was done so that a zip code such as 'AAAAA' could not be entered. We also updated the Full_Address__c formula field on the same object accordingly to correspond with this change.

**25 December**

Removed Timestamp__c field from Search__c object. The point of the field was to allow us to ignore searches that were far in the past in our reports and dashboards, but because the field was a formula field with a value of DateTime.Now(), it always updated to the current time and thus would have never achieved its purpose. Luckily, one of the standard fields made with every custom object is the CreatedDate field, which will fulfill our needs. Because it no longer was needed and didn't work as intended in the first place, we removed the Timestamp__c field.

**26 December**

Edited search layout on Residence__c object to also include office location name. Unfortunately, the Residence__c Id field has to be included on and be the first item in the search layout, but this at least makes our scheduling a little prettier and will actually allow our customers to know where they're scheduling an appointment instead of just presenting them with a list of Ids that mean nothing to them.

**28 December**

Edited the validation rule on the Appointment__c object. The validation rule previously prevented Appointment__c records from being saved if the start time in the past; this blocked any updating of appointments that have already occurred. We needed to update appointments that have already occurred because we have a scheduled Apex job that runs weekly and updates the Status__c field on the Appointment__c record to 'Completed' if the appointment has been completed in the past week (this then triggers a process that sends surveys to customers). In order to meet this need, the validation rule now prevents records from being saved if the start time is in the past unless the Status__c field is set to 'Completed'.

**29 December**

While Keaton was testing the display for the Appointments that the Customers request on the Search Page, he informed Ben that the Start Time of the Appointments began 5 hours after the time requested. For example, an appointment requested at 8:00 AM Start Time would display as 1:00 PM Start Time when requested. The reason for this logical error is due to the default time in the Appointment__c Object being in Greenwich Time, not Eastern Standard Time USA.  Ben modified Keaton's Controller to remove the additional 5 hours added to the time displayed. In the future, there is likely a way to modify the settings in the Org to where it will not set the time to Greenwich by default.