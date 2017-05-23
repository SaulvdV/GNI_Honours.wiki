To implement this system we built a microservice-based system that incorperates 7 microservices(in the first version) which each can be ran seperately and have their own database.
![Alt text](GNI_Honours/SubmissionDocumentV1.pdf?raw=true "System Overview")

* LedgerService - keeps track of the balance of all accounts in the system, and updates the balance of accounts after transactions.
* PinService - Handles all incoming Pin/Atm requests and makes sure they are processed correctly in the system, issues Pin Cards to customers and keeps track of the accountNumber and customer each Pin Card belongs to.
* TransactionRecieveService - Handles all received transactions requests destined for an account in our system and makes sure these are processed correctly.
* TransactionDispatchService - Processes transaction request that are sent from an account in our system.
* UsersService - Handles all customer data(e.g. name, address, phone number) and links a customer to one or more accountNumbers.
* UIService - Handles all user input. Used to make most requests, for example a customer can request for a transaction to be executed, or request a new pin card.
* AuthenticationService - Authenticates a customer, keeps track of login information for customer accounts and issues cookies to customers when they log in.