# Welcome to the BankAccount wiki!

## Project details

The Task
A NAB saving account allows customers to perform the following types of transaction:
1. Bill payment (BP)
2. Fund transfer (FT)
3. International transfer (IT)
As well as type, each transaction has an amount, date and description. 

Input:
1. A savings account with a given balance. A positive amount represents credit and a negative amount represents debit.
2. A list of transactions to be processed in the given savings account.

Output:
Create one or more classes that provide the following functionalities:
1. List all transactions
2. Find transactions by one or more types
3. Find transactions by date range
4. Display the account balance after all the transactions have been processed

Sample Input:
==================================================================
+1000.00
+500.00,FT,03/08/2015,salary
-100.00,BP,05/08/2015,pay credit card
-100.00,IT,04/08/2015,send money oversea
-200.00,BP,05/09/2015,pay credit card
+500.00,FT,03/09/2015,salary
-100.00,BP,05/09/2015,pay health insurance
-100.00,BP,05/10/2015,pay credit card
+500.00,FT,03/10/2015,salary
+500.00,FT,03/11/2015,salary
==================================================================
Saving account starts with a balance of $1000.00. After processing all the transactions, the final account balance should be $2400.00.

### My Assumptions on this Project.

1. Input is given in a csv file.
2. The first record is always the balance record.
3. Description does not have commas.

This Project is developed on latest spring framework with inbuilt Tomcat server.
I have used RAM database to store the data.

TO start the tomcat server plz use below command on command prompt
C:\ccviews\BankAccount>mvn clean spring-boot:run
