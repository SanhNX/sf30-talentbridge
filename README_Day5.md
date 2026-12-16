## Day 5 - Recruiters and Hiring Managers

### What I completed

- Created a Hiring Manager Salesforce user with the Standard User profile.
- Configured Field-Level Security for the Application Stage field.
- Created a permission set: `TB_Hiring_Manager`.
- Granted Read access to Job Opening, Candidate, and Application objects.
- Assigned the Hiring Manager permission set to the user.
- Created another permission set: `TB_Recruiter`.
- Configured Read, Create, and Edit object permissions.
- Configured field permissions for the Application Stage field.
- Tested user access by logging in as the Hiring Manager.

### Key Learnings

- **Users:** Represent individuals who access a Salesforce Org.
- **Profiles:** Define baseline permissions for users.
- **Field-Level Security (FLS):** Controls whether users can view or edit specific fields.
- **Permission Sets:** Grant additional permissions without creating more profiles.
- **Object Permissions:** Control access to records at the object level.
- **Login As User:** Allows administrators to test the application from another user's perspective.

### Technical Notes

Permission Sets:
- `TB_Hiring_Manager`
- `TB_Recruiter`

Objects:
- `Job_Opening__c`
- `Candidate__c`
- `Application__c`

Field:
- `Stage__c`

### Biggest Learning

I learned how Salesforce manages user access through Profiles, Field-Level Security, and Permission Sets. Testing permissions as an actual user is essential to verify that security configurations work as expected.

### Next Step

Day 6 - Continue building the TalentBridge recruitment application.

#Salesforce #SalesforceDeveloper #PermiesIntelliSF30