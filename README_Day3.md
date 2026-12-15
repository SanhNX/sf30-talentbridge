## Day 3 - Candidates and Applications

### What I completed

- Created a custom Salesforce object: `Candidate__c`.
- Added Email, Phone, and Total Experience fields.
- Created a junction object: `Application__c`.
- Configured two Master-Detail Relationships:
  - Application to Job Opening.
  - Application to Candidate.
- Created a Stage picklist with Applied, Screening, Interview, Offered, Hired, and Rejected values.
- Created three Candidate records: Priya Sharma, Arjun Reddy, and Sneha Rao.
- Created three Application records linking candidates to job openings.
- Added a Roll-Up Summary field to count applications on each Job Opening.

### Key Learnings

- **Junction Objects:** Used to implement many-to-many relationships between Salesforce objects.
- **Master-Detail Relationships:** Establish parent-child relationships and support record ownership and roll-up calculations.
- **Auto Number:** Automatically generates unique record names.
- **Roll-Up Summary:** Calculates aggregated values from related child records.
- **Relationship Fields:** Allow Salesforce records to reference related records.

### Technical Notes

Custom Objects:
- `Candidate__c`
- `Application__c`

Relationship Fields:
- `Job_Opening__c`
- `Candidate__c`

Roll-Up Summary:
- `Applicant_Count__c`

### Biggest Learning

I learned how to implement a many-to-many relationship using a junction object with two Master-Detail Relationships and how to use Roll-Up Summary fields to aggregate related records.

### Next Step

Day 4 - Rules That Protect the Data.

#Salesforce #SalesforceDeveloper #PermiesIntelliSF30