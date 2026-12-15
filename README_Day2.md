## Day 2 - Job Openings

### What I completed

- Created a custom Salesforce object: `Job_Opening__c`.
- Configured the Record Name as `Job Title`.
- Created custom fields:
  - `Client__c`: Lookup Relationship to Account.
  - `Status__c`: Picklist with Open, On Hold, and Closed values.
  - `Min_Experience__c`: Number field with 1 decimal place.
- Created three Job Opening records:
  - Salesforce Developer - Nimbus Software - Open - 2 years.
  - QA Engineer - Orbit Fintech - Open - 1 year.
  - Java Lead - Nimbus Software - Closed - 6 years.
- Created an **Open Jobs** List View with a filter: Status equals Open.
- Verified that Job Openings appear in the Account Related List.
<img width="3456" height="1630" alt="image" src="https://github.com/user-attachments/assets/1c748071-7350-40af-b67c-3319af60d689" />
<img width="3420" height="882" alt="image" src="https://github.com/user-attachments/assets/21234a0a-22d7-4088-a0ce-ca5c92d632f3" />
<img width="3456" height="2478" alt="image" src="https://github.com/user-attachments/assets/d51175cc-531a-4928-b2a3-e807aaee46c7" />

### Key Learnings

- **Custom Objects:** Used to store business data that standard Salesforce objects do not cover.
- **Lookup Relationships:** Connect Job Opening records to existing Account records.
- **Picklists:** Help maintain consistent data by restricting field values.
- **Field Label vs. API Name:** Labels are displayed to users, while API names are used in Apex and integrations.
- **List Views:** Allow users to filter and organize records based on specific criteria.
- **Related Lists:** Display associated records through object relationships.

### Technical Notes

Custom Object API Name:
`Job_Opening__c`

Custom Field API Names:
- `Client__c`
- `Status__c`
- `Min_Experience__c`

### Biggest Learning

I learned how to design a basic Salesforce data model using custom objects, fields, and lookup relationships to represent real business requirements.

### Next Step

Day 3 - Continue building the TalentBridge recruitment application.

#Salesforce #SFCC #SalesforceDeveloper #PermiesIntelliSF30
