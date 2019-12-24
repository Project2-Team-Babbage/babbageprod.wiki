This page lists the standard and custom objects that we used, as well as their fields, field data types, and whether the field is required or not.

**Office_Location__c**
* Full_Address__c 
    * formula
Name (text)
Zip_Code__c (text) (required)
State__c (text) (required)
City__c (text) (required)
Street_Address__c (text) (required)
Phone__c (phone)

Doctor__c
AccountId (lookup)
Email (email) (uses a validation rule to be required)
Sex__c (picklist) (required)
Language__c (multi-select pick list)
Specialization__c (pick list) (validation rule to be required)
Name (text)
Number_of_Ratings__c (roll-up summary)
Total_Rating_Score__c (roll-up summary)
Average_Rating__c (formula)

Customer__c
AccountId (lookup) (do we need?)
Birthdate (date)
Email (email) (validation rule to be required)
MailingAddress (address)
Phone (phone)
Age__c (number)
Sex__c (picklist) (required)
Name (text)
Conditions__c (multi-select pick list)

Search__c
Timestamp__c (formula)
Specialization__c (pick list)
Language__c (multi-select pick list)
Sex__c (pick list)
Customer__r (master-detail relationship)

Appointment__c
Name (auto number)
Start_Time__c (date/time) (required)
End_Time__c (formula)
Customer__r (lookup) (required)
Doctor__r (master-detail)
Description__c (text area)
Language_Preference__c
Status__c (picklist) (required)
Doctor_Message__c (text area)
Residence__c (lookup) (required)

Doctor_Survey__c
Rating__c (number) (required) (uses a validation rule to be between 1 and 5)
Comments__c (long text area)
Reviewer__r (lookup) (required)
Doctor__r (master-detail)

Office_Survey__c
Rating__c (number) (required) (uses a validation rule to be between 1 and 5)
Comments__c (long text area)
Reviewer__r (lookup) (required)
Office_Location__r (master-detail)

Residence__c
Doctor__r (master-detail)
Office_Location__r (master-detail)