## Examples: Use of IValueReader interface

### 1. Reading the Company field of a lead object

    public class LeadCompanyReader implements IValueReader{
      public Object getValue(Object objectToGetValueFrom) {
        return ((Lead)objectToGetValueFrom)
          .Company;
      }
    }

    final String COMPANY_NAME = 'My Company';
    Lead testLead = new Lead(Company = COMPANY_NAME);
    System.assertEquals(COMPANY_NAME, new LeadCompanyReader().getValue(testLead));
---
### 2. Reading the company field depending on object type 

  This implementation of the IValueReader interface uses `instanceOf` to read a different field of the entry based on it's sObject type

    public class CompanyReader implements IValueReader{
      public Object getValue(Object objectToGetValueFrom) {
        if(objectToGetValueFrom instanceOf Lead) {
          return ((Lead)objectToGetValueFrom)
            .Company;
        }

        if(objectToGetValueFrom instanceOf Account) {
          return ((Account)objectToGetValueFrom)
            .Name;
        }

        if(objectToGetValueFrom instanceOf Contact) {
          return ((Contact)objectToGetValueFrom)
            .Account.Name;
        }

        return NULL;
      }
    }

Now the reader is able to access:

a leads `Company`-field:

    final String COMPANY_NAME_LEAD = 'My Lead Company';
    Lead testLead = new Lead(Company = COMPANY_NAME_LEAD);
    System.assertEquals(COMPANY_NAME_LEAD, new CompanyReader().getValue(testLead),
      'getValue(Lead) must return is\'s Company field.');

an accounts `Name`-field:

    final String COMPANY_NAME_ACCOUNT = 'My Account Company';
    Account testAccount = new Account(Name = COMPANY_NAME_ACCOUNT);
    System.assertEquals(COMPANY_NAME_ACCOUNT, new CompanyReader().getValue(testAccount),
      'getValue(Account) must return an its\'s Name field.');

a Contacts `Account.Name`-field

    final String COMPANY_NAME_CONTACT = 'My Contact Company';
    Account accountOfContact = new Account(Name = COMPANY_NAME_CONTACT);
    Contact testContact = new Contact(Account = accountOfContact);
    System.assertEquals(COMPANY_NAME_CONTACT, new CompanyReader().getValue(testContact),
      'getValue(Contact) must return its\'s Account\'s Name field.');

---
For further examples see class `MapUtility_MappingMainTest`.