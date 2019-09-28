# Objective:
* Using nodejs and expressjs to implement CRUD functionalities on customer JSON file.

# Implementation:
1. Installed expressjs using command  “npm install express –save”.<br>
   Installed yarg, loadash, fs using the below commands.<br>
  “npm install yarg –save” <br>
  “npm install loadash –save” <br>
  “npm install fs –save” <br>

2. Created customerData.json , cutomer.js and app.js. Imported customer.js into app.js

3. Added command line options to access the customer data in “customerData” JSON file.

   ![](https://github.com/Sbhavyarao/ASE_lab6/blob/master/Screenshots/1.PNG?raw=true)


4. Created yargs commands for CRUD operations

   ![](https://github.com/Sbhavyarao/ASE_lab6/blob/master/Screenshots/2.PNG?raw=true)


5. Created “featchCustomers” and “saveCustomers” to read and write the data from/to customerData.json file.


   ![](https://github.com/Sbhavyarao/ASE_lab6/blob/master/Screenshots/3.PNG?raw=true)


6. Perfomed add operation by creating “add” command in app.js and “addcustomer()” in customer.js file with command 
   properties custID, custName, custEmail


   ![](https://github.com/Sbhavyarao/ASE_lab6/blob/master/Screenshots/4_1.PNG?raw=true)


   ![](https://github.com/Sbhavyarao/ASE_lab6/blob/master/Screenshots/4_2.PNG?raw=true)


7. In a similar way displayed customerdat by configuring “list” command and also created featchCustomer method in 
   customer.js file 


    ![](https://github.com/Sbhavyarao/ASE_lab6/blob/master/Screenshots/5_1.PNG?raw=true)


    ![](https://github.com/Sbhavyarao/ASE_lab6/blob/master/Screenshots/5_2.PNG?raw=true)


8. Performed update operation by configuring “update” command in app.js and updateCustomer method in customer.js 
   file.Update operation will update the data for any existing customer.

    ![](https://github.com/Sbhavyarao/ASE_lab6/blob/master/Screenshots/6_1.PNG?raw=true)


    ![](https://github.com/Sbhavyarao/ASE_lab6/blob/master/Screenshots/6_2.PNG?raw=true)


9. Performed “read” operation by configuring “read” command in app.js and getCustomer method in customer.js file.


    ![](https://github.com/Sbhavyarao/ASE_lab6/blob/master/Screenshots/7_1.PNG?raw=true)


    ![](https://github.com/Sbhavyarao/ASE_lab6/blob/master/Screenshots/7_2.PNG?raw=true)

10. Performed “delete” operation by configuring “remove” command in app.js and “remove” method in customer.js file.


    ![](https://github.com/Sbhavyarao/ASE_lab6/blob/master/Screenshots/8_1.PNG?raw=true)


    ![](https://github.com/Sbhavyarao/ASE_lab6/blob/master/Screenshots/8_2.PNG?raw=true)


# Sample Output:
1. For adding and removing a customer.


    ![](https://github.com/Sbhavyarao/ASE_lab6/blob/master/Screenshots/output1.PNG?raw=true)

2. For listing and updating a customer.

    ![](https://github.com/Sbhavyarao/ASE_lab6/blob/master/Screenshots/output2.PNG?raw=true)


# Conclusion:

* After completing this assignment we got an idea about how CRUD operations can be performed using nodejs and expressjs.