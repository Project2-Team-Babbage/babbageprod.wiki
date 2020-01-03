            The Following Aura Components, Javascript Handlers, and Apex Controllers Were Written To Create 
                                           The CustomerAppointmentPage
----------------------------------------------------------------------------------------------------------------------------

The CustomerAppointmentPage Aura component is the top-level component and contains the following Aura components ConfirmedAppointmentDisplay, PendingAppointmentDisplay, RescheduledAppointmentDisplay, and RejectedAppointmentDisplay.

CustomerAppointmentPage contains four tabs for each status category (Status__c field on the Appointment__c cObject) of all appointments requested by the customer. The customer clicks on one of the four tabs. The tab displays the appointment names in a drop down list.

Within the CustomerAppointmentPage, there are four Lightning Aura Component Pages inside, ConfirmedAppointmentDisplay, PendingAppointmentDisplay, RescheduledAppointmentDisplay, and RejectedAppointmentDisplay. Each one of the four Aura Component pages displays the Customer's appointments with a specific Status__c category of: 'Confirmed', 'Pending', 'Rescheduled', or 'Rejected'.

Each one of those four Aura Component pages have their own Javascript Handler that calls one of four Apex Methods, from the Apex Controller, CustomerAppointmentPageController.  Each method selects the Appointment from the Appointment__c cObject based on the value of the Status__c.