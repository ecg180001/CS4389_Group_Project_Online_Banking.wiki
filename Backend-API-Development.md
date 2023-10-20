Backend API endpoints:

* Auth Login Request
* User
> * Get username (given loggedincheck)
> * Get email id (given loggedincheck)
> * Get public accounts id(s) (given loggedincheck)
* Account
> * Get current balance (given accountid)
> * Get account type (given accountid) 
> * Get private account id (given accountid, loggedincheck)
* Transactions Data
> * Get full single transaction data (given loggedincheck, accountid)
> * Get multiple transactions data (given loggedincheck, accountid)
> * Get transactions over time (given loggedincheck, accountid)
> * Get transactions within amount (given loggedincheck, accountid)
> * Get transactions by type (given loggedincheck, accountid)
> * Get transactions id(s) (given loggedincheck, accountid)
* Transactions
> * Initiate transaction (given amount, receiverpublicid, loggedincheck)
> * Receive transaction (given loggedincheck, accountid, transactionid)
> * Initiate self transaction (given amount, accountid, loggedincheck)
> * Request transaction (given amount, senderpublicid, loggedincheck)
> * Dispute transaction (given amount, transactionid, loggedincheck)