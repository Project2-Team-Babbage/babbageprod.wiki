**19 December**

Changed the data type of the Zip_Code__c field on Office_Location__c from text to number with a length of five. This was done so that a zip code such as 'AAAAA' could not be entered. We also updated the Full_Address__c formula field on the same object accordingly to correspond with this change.

**25 December**

Removed Timestamp__c field from Search__c object. The point of the field was to allow us to ignore searches that were far in the past in our reports and dashboards, but because the field was a formula field with a value of DateTime.Now(), it always updated to the current time and thus would have never achieved its purpose. Luckily, one of the standard fields made with every custom object is the CreatedDate field, which will fulfill our needs. Because it no longer was needed and didn't work as intended in the first place, we removed the Timestamp__c field.