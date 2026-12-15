## Day 4 - Rules That Protect the Data

### What I completed

- Created a validation rule on Candidate to prevent negative experience values.
- Created a validation rule on Application to prevent new applications for closed job openings.
- Used cross-object relationship references to access Job Opening status.
- Created a Formula field: Meets Experience.
- Compared candidate experience with the minimum experience required by the job.
- Tested validation rules and verified the formula results.

<img width="3452" height="1392" alt="image" src="https://github.com/user-attachments/assets/74deee25-1d61-493d-bf43-36a9a32a2c6f" />


### Key Learnings

- **Validation Rules:** Prevent users from saving records that do not meet business requirements.
- **AND():** Returns TRUE when all specified conditions are TRUE.
- **ISNEW():** Identifies records being created for the first time.
- **ISPICKVAL():** Checks a specific Picklist value.
- **Cross-Object Formulas:** Access fields from related Salesforce objects.
- **Formula Fields:** Automatically calculate values based on other fields without requiring manual updates.

### Technical Notes

Validation Rule: `Experience_Not_Negative`

```sql
Total_Experience__c < 0
```

Validation Rule: `Job_Must_Be_Open`

```sql
AND(
    ISNEW(),
    ISPICKVAL(Job_Opening__r.Status__c, "Closed")
)
```

Formula Field: `Meets_Experience__c`

```sql
Candidate__r.Total_Experience__c >=
Job_Opening__r.Min_Experience__c
```

### Biggest Learning

I learned how to enforce business rules using Validation Rules and how to use Cross-Object Formula fields to evaluate related records without writing Apex code.

### Next Step

Day 5 - Continue building the TalentBridge recruitment application.

#Salesforce #SalesforceDeveloper #PermiesIntelliSF30
