This page lists the standard and custom objects that we used, as well as their fields, field data types, and whether the field is required or not. Note that all formula fields are populated by default and all master-detail relationship fields are required by default. Also note that Doctor__c and Customer__c are not custom objects, but record types of the Contact standard object. Some of the fields on these record types use validation rules to be required rather than being a required field, either because they are only required for one of the record types (e.g. the Customer__c Contact record type is not required to have a specialization, unlike the Doctor__c Contact record type) or because they are standard fields so we cannot edit them (e.g. Email on Contact). 

**Office_Location__c**
* Full_Address__c 
    * formula
* Name
    * text
* Zip_Code__c
    * text
    * required
* State__c
    * text
    * required
* City__c
    * text
    * required
* Street_Address__c
    * text
    * required
* Phone__c
    * phone<br/><br/><br/>

**Doctor__c** (Record Type of Contact)
* AccountId
    * lookup
* Email
    * email
    * uses a validation rule to be required
* Sex__c
    * picklist
    * required
* Language__c
    * multi-select pick list
    * defaults to English
* Specialization__c
    * pick list
    * uses a validation rule to be required
* Name
    * text
* Number_of_Ratings__c
    * roll-up summary
* Total_Rating_Score__c
    * roll-up summary
* Average_Rating__c
    * formula<br/><br/><br/>

**Customer__c** (Record Type of Contact)
* AccountId
    * lookup
* Birthdate
    * date
* Email
    * email
    * uses a validation rule to be required
* MailingAddress
    * address
* Phone
    * phone
* Age__c
    * number
* Sex__c
    * picklist
    * required
* Name
    * text
* Conditions__c
    * multi-select pick list<br/><br/><br/>

**Search__c**
* Timestamp__c
    * formula
* Specialization__c
    * pick list
* Language__c
    * multi-select pick list
* Sex__c
    * pick list
* Customer__r
    * master-detail relationship<br/><br/><br/>

**Appointment__c**
* Name
    * auto number
* Start_Time__c
    * date/time
    * required
* End_Time__c
    * formula
* Customer__r
    * lookup
    * required
* Doctor__r
    * master-detail
* Description__c
    * text area
* Language_Preference__c
    * picklist
    * defaults to English
* Status__c
    * picklist
    * required
* Doctor_Message__c
    * text area
* Residence__c
    * lookup
    * required<br/><br/><br/>

**Doctor_Survey__c**
* Rating__c
    * number
    * required
    * uses a validation rule to be between 1 and 5
* Comments__c
    * long text area
* Reviewer__r
    * lookup
    * required
* Doctor__r
    * master-detail<br/><br/><br/>

**Office_Survey__c**
* Rating__c
    * number
    * required
    * uses a validation rule to be between 1 and 5
* Comments__c
    * long text area
* Reviewer__r
    * lookup
    * required
* Office_Location__r
    * master-detail<br/><br/><br/>

**Residence__c**
* Doctor__r
    * master-detail
* Office_Location__r
    * master-detail