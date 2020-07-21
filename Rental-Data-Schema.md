## Format Documentation
The format the schema will be documented in:

**FieldName**: Data Type, Description

### User Accounts
* **UserId**: Integer, Sequential Id Number
* **FirstName**: String, Alphabetic First Name
* **LastName**: String, Alphabetic Last Name
* **Email**: String, Structured as FirstName.LastName@domain.tld
* **PhoneNumber**: String, Format Based on [Bogus Phone Format](https://github.com/bchavez/Bogus/blob/484a33c952bad14563a83ce8197387a096cdbb04/Source/Bogus/data/en.locale.json#L8936)
* **Address**: String, Randomized Fake Address (will not geolocate)
* **State**: String, Two character State Postal code
* **ZipCode**: String, Five character Zip Code
* **CreditCardNumber**: String, Random credit card number with valid Luhn checksum
* **CreditCardExpiration**: DateTime, Valid Credit Card expiration
* **MemberSince**: DateTime, Date/Time of Account creation
### Kiosks
### Rental Transactions