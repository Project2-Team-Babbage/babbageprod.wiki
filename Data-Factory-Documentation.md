This document covers the data factory functions in the DataFactory.cls file as well as their individual function purposes. 

**CreateAll(Integer n)**

Initializes the Doctor and Customer Accounts if they are not already in the database. Also creates:
* n number of office locations
* n number of Doctors
* n number of customers
* 3 residences Doctor
* 3 appointments per Customer
* 6 searches per Customer
* 3 surveys per Doctor
* 3 surveys per Office Location


**InitalizeAccounts()**

Initializes the Doctor and Customer Accounts if they are not already in the database.

**CreateOfficeLocations(Integer n)**

Creates n number of  randomly generated office locations

**CreateContacts(Integer n)**

Creates n number of randomly generated Doctors and n number of randomly generated Customers. 

**CreateResidences(Integer n)**

Creates n number of random residences for each Doctor. Should be called only if there are existing office locations and doctor contacts

**CreateAppointments(Integer n)**

Creates n number of random appointments for each Customer. Should be called only if there are existing Doctors, Customers, and Residences

**CreateSearches(Integer n)**

Creates n number of random searches for each Customer. Should be called only if there are existing Customers and Doctors

**CreateDoctorSurveys(Integer n)**

Creates n number of random surveys for each Doctor. Should be called only if there are existing Customers and Doctors

**CreateOfficeSurveys(Integer n)**

Creates n number of random surveys for each Office. Should be called only if there are existing Customers and Office Locations