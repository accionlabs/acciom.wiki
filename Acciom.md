**Introduction**
__________________

Acciom is a data quality assurance tool , efficient enough to qualify your data against various quality parameters. Quality parameters include completeness, consistency, uniqueness, validity, accuracy . Quality tests can be executed against various types of data source like postgress, mysql, sql server, Amazon Redshift(Datawarehouse software) etc.

**Day to Day Challenges**
_________________________

As amount of data grows , what grows simultaneously is the difficulty to ensure that data lying is good enough to be leveraged by a wider range of users to support a greater number of decisions that impact the bottom line every day. 

* Slow running sql queries
* Handling Complex queries
* Ability to write complex query
* Comparing row to row by naked eye very exhaustive
* generally manual testers move forward by sampling which doesn't provide good quality assurance .

** How does Acciom helps **
* Leave query building to us 
* 99.9% efficiency 
* Fully automated quality tests

**Use Cases**
________________

# New Acciom user
* User Register by filling the required credentials
* If email-id already registered then throw appropriate error 
* If registered successfully then redirects to login page.

#### Test Suite Upload
* Acciom user prompted for credentials
* On successful authentication session token is issued and user is redirected to file upload page.
Next user upload the Test Suite,service parse the suite and stores in DB and also return 
success message to the UI.Once user execute the Test Suite,in service it loop through the Test Suite and execute each Test Cases.
If Test Case is Null check or Count Check or Duplicate or DDL Check,service calls the particular function,it perform the check and generate their results which stores in DB.
If Test Case is Data Validation,in a service,spark is called through subprocess  which perform the check and return result to the service then service stores result in DB.
Service calls the DB,and return the result to the UI.
UI displays the result of each Test Case in different colours
    Test Case Pass: Blue
    Test Case Fail: Red
    Test Case waiting: Orange
    Test Case Error: White

**Architecture**
__________________





