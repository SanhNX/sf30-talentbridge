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

<img width="3428" height="886" alt="image" src="https://github.com/user-attachments/assets/596a6648-2833-4c20-aed6-19afa3b4ac91" />
<img width="3450" height="1396" alt="image" src="https://github.com/user-attachments/assets/f2b3121a-0287-49b5-9f34-f28960ceb7b0" />
<img width="3456" height="930" alt="image" src="https://github.com/user-attachments/assets/9730047f-584a-4191-847b-e224016855c6" />
<img width="3438" height="1416" alt="image" src="https://github.com/user-attachments/assets/52c2b0a7-2f83-427e-8ca9-5afcef141d31" />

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
