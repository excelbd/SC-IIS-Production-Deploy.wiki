# Deploy Application on Your Server

**Now Login to Server with your following Credential `{userName & password}` which you have already provided. You can simply login with your default Application `Remote Connection` for `Windows` and `Remmina` for `Linux`**

# Let's get start 

* Brows your directory -> `C: -> inetpub -> wwwroot` Create a `Folder` with name `ETL-SmartCare.Api`
* Create `3` More `Folder` inside the directory `ETL-SmartCare.Api` with `admin` , `api` and `web` this name
* `Copy` All Release files one by one which we have already publish in our projects path `bin\Release\net6.0\publish` and `Past` over the directory which we just now created  

![image](https://user-images.githubusercontent.com/106147860/221407099-85a99b95-489e-4f2f-98ea-fcef1d83e23f.png)

# Configure Apps Connectivity 

**Configure ADMIN Apps**

* Open your `appsettings.json` file from `ETL-SmartCare.Api` Apps & update database connection with your credential which you have already completed on `Configure Database` this part.

![image](https://user-images.githubusercontent.com/106147860/221407175-e85c7f36-10a5-403f-acb9-9e2b94cc0688.png)
  
**Configure API Apps**


**Configure WEB Apps**

* Open your `appsettings.json` file from `Web` Apps & update api connection `Base Url` with your `domain` name which is used for run `API` Applicaiton

![image](https://user-images.githubusercontent.com/106147860/221407450-0a740aaf-29dc-4945-b848-e9c5e1c5cb8b.png)




# Create Site In IIS Manager

* Open your `IIS Manager`  the Expand `Sites`

* To add new site `Right Click` on `Sites` -> `Add Website`

![image](https://user-images.githubusercontent.com/92359442/182019879-ab9289ea-e0e4-45f3-a1d9-8358e9da1d18.png)

* Enter Site Name -> `SC-Api`
* Define Physical path -> `C:\inetpub\wwwroot\sc\api`
* Host Name  ->`staging-sc.api.arcapps.org`

![image](https://user-images.githubusercontent.com/106147860/221407313-a09cbc48-6c85-430a-ac8e-62f172c441bc.png)
* Click OK


* **Replicate Same Process for `API` And `Web` Apps** 
* Now you will get view like this on your `IIS Manager`

![image](https://user-images.githubusercontent.com/106147860/221407538-2c64f554-f53e-45a4-ac48-f604dab12596.png)

# Handel Error

If you got any kind of error that related on Deployment you can simply study on [this](https://www.c-sharpcorner.com/article/deploy-asp-net-core-to-iis-by-visual-studio/) article & try to figure it out.
