# Configure Database

* Open your `SSMS`

* Brows `Security` -> `Login` -> `sa` then Right Click on `sa` go to `Properties` 

![image](https://user-images.githubusercontent.com/92359442/182020249-cec48cc1-92ad-4553-88c8-1ec50e1c2cea.png)

* Then Go to `General` & update with your password 

* Click `Status` and Enable `Login` then Click `Ok`

![image](https://user-images.githubusercontent.com/92359442/182020373-a24ceddd-29d5-498d-b976-2ddcb3d594d7.png)

* Now Restart the Connection `Right Click Over the Connection` -> `Restart`

![image](https://user-images.githubusercontent.com/92359442/182020430-dc2f03fc-2755-444b-b3a4-8ae6e48276c1.png)

* Once Restart Complete we have to enable `Security Login` 

* To Enable the `ecurity Login `Right Click Over the Connection` And go to-> `Properties` -> `Security` then select `Successfully Logins Only` Press `OK`

![image](https://user-images.githubusercontent.com/92359442/182020559-098cde52-bafd-47fa-9070-f2657f1b4a33.png)

* And again Restart the Connection `Right Click Over the Connection` -> `Restart`

* Once Restart is Completed then Login your `Database` for `Cross Validation` with user name `sa` and `password` what you have already provided.

![image](https://user-images.githubusercontent.com/106147860/221406633-9e91a8f8-92ca-4d74-9dcd-0e0e161ab1ec.png)


# Restore Database

* Copy your Database and past it on a Directory called `db`
* Restore the Database from your `SSMS` 
* Select `Database` and `Right Click` On it then -> `Restore Database`

![image](https://user-images.githubusercontent.com/92359442/182020811-dcb89ed9-125e-4c16-aa0b-082b67ec4c98.png)

* Click `Device` -> `Add` -> `Select Path -> C:\DB\CMIS.IPD` and select your `SC.bak` file. Make sure to your database should be `.bak` extension. 

![image](https://user-images.githubusercontent.com/106147860/221406474-101a0af4-cc3d-414d-9090-d477e43c5ca8.png)

* Now Your Database is Restore Successfully 

![image](https://user-images.githubusercontent.com/106147860/221406546-a196d486-4d0d-4cac-af77-adc66960da8b.png)

* If you have more Database Simply follow this documentation to restore all of the database

**Our Database Configuration Part is Completed** 

# Handel Error

If you got any kind of error that related on `SSMS` Configuration you can simply study on [this](https://www.dundas.com/support/learning/documentation/installation/how-to-enable-sql-server-authentication) article & try to figure it out.



 
