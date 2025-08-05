# Building Your DB Serve and Interact With Your DB Using An App
Once your database is set up, your application connects to it over the internet using secure credentials to perform operations like storing, reading, or updating data. This setup allows you to build scalable and reliable apps without managing complex backend systems. AWS ensures the database is secure, available, and can grow as your app grows.

How the Infrastructure is in the Beginning:

<img width="624" height="300" alt="image" src="https://github.com/user-attachments/assets/b2fc7825-15f2-41e0-bba6-ed5b89408aec" />


The Following Steps are as follows:

**STEP 1: CREATE A SECURITY GROUP FOR THE RDS(RELATIONAL DATABASE SERVICE) DB INSTANCE**

* In the AWS Management Console, select the **Services** Menu > Select **VPC** under **Networking & Content Delivery**.
* In the left navigation pane > Click **Security Groups.**

<img width="624" height="184" alt="image" src="https://github.com/user-attachments/assets/62149f1d-96c6-480e-9e0a-6534835354d4" />



**STEP 2: CREATE A DB SUBNET GROUP**

* In the AWS Management Console, select the **Services** Menu > Select **RDS** under **Database**.
* In the left navigation pane > Click **Security Groups.**

In the **Add Subnets** section for _Availability zones_, click the dropdown icon then:
* Select the First Availability Zone.
* Select the Second Availability Zone.

For Subnets, click the dropdown icon then:

<img width="624" height="123" alt="image" src="https://github.com/user-attachments/assets/e65dff7f-3c26-43bf-88d3-9dc57745b78f" />



**STEP 3: CREATE AN AMAZON RDS DB INSTANCE**

<img width="624" height="86" alt="image" src="https://github.com/user-attachments/assets/86761f33-f0ff-4b15-aef3-1b46c7b15f54" />


Under the **Engine Options** section, for **Engine Type**, choose **MySql**
For **Templates**, choose **Dev/Test**.
For **Availability and durability**, choose **Multi-AZ DB Instance**
Under **Instance configuration**, configure the following for DB instance class:

<img width="445" height="78" alt="image" src="https://github.com/user-attachments/assets/6cde6f16-89b4-4e5a-b3c6-ff6891983a9e" />



<img width="624" height="94" alt="image" src="https://github.com/user-attachments/assets/80fd3ef5-b05e-41e8-9d89-d456181f71fa" />



<img width="624" height="145" alt="image" src="https://github.com/user-attachments/assets/b782269d-a183-42fb-b6aa-eec4a81cbc30" />



<img width="624" height="137" alt="image" src="https://github.com/user-attachments/assets/d8797eb0-e31c-4d8c-9f5c-3f20d508199f" />



<img width="624" height="139" alt="image" src="https://github.com/user-attachments/assets/fad9975c-603c-4202-8b15-87d1be43a990" />



<img width="624" height="139" alt="image" src="https://github.com/user-attachments/assets/69b5af2e-831f-4dbf-bb97-38e01f058d0c" />



<img width="624" height="139" alt="image" src="https://github.com/user-attachments/assets/0c1dab14-beb7-4862-b4ed-bd85a3282392" />



<img width="624" height="136" alt="image" src="https://github.com/user-attachments/assets/ad37dbae-3011-4f19-b5ea-103eabba9c0e" />



<img width="624" height="282" alt="image" src="https://github.com/user-attachments/assets/cb31de54-e5a0-490f-b9c0-c8cbe26c2c63" />





* Wait until **Status** changes to **Modifying** or **Available**.
* Scroll down to the Connectivity & Security section and copy the Endpoint field
* Paste the endpoint value into a text editor, to use it later in the lab.

**STEP 4: INTERACT WITH YOUR DATABASE**

<img width="624" height="135" alt="image" src="https://github.com/user-attachments/assets/1364c07e-b58c-4cac-b727-51f9bda4ca6f" />




<img width="624" height="223" alt="image" src="https://github.com/user-attachments/assets/d0a7551b-fdc3-43e3-a783-d578d94d4c69" />




<img width="624" height="227" alt="image" src="https://github.com/user-attachments/assets/fae4a051-7ad5-477d-9c13-16e470f4a2f2" />



The Address Book application is using the RDS database to store information.
Test the Web application by adding, editing and removing contacts.
The data is being persisted to the database and is automatically replicating to te second AZ.



<img width="624" height="320" alt="image" src="https://github.com/user-attachments/assets/212f5896-34ad-4dce-b833-f4c7b7fb1f35" />




_All the steps are completed. These are all the steps you need for Building Your DB Server and Interact With Your DB Using an App._

