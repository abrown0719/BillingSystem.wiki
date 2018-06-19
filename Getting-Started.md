# Before we begin

Download the application [here](https://github.com/BBloggsbott/BillingSystem/releases/tag/v1.0.0).

This application generates a number of internal files. So before we set up the application, create a folder somewhere in your file system and download the .jar file into that folder.

# First Run

When the application is run for the first time, it will begin with a set-up screen.

You will have to enter a **username**, **password**, **name**, **GMail EmailID**, and the **Company details**. 

The details entered create the first user, with admin privileges. When the set up is completed, a login screen will appear.

# Login

![Login Screen](https://github.com/abrown0719/BillingSystem/blob/master/imgWiki/login.jpg)

Login will prompt you to enter a username and password. If they are valid you will be brought to the home screen.

# Home Screen

![Home Screen](https://github.com/abrown0719/BillingSystem/blob/master/imgWiki/home.jpg)

The home screen dispays a number of operations. Once you finish any operation, you will be brought back to this screen. If you are an admin user, you will also see a user handling button. Click below to explore the possible operations.

* [Add Product](https://github.com/abrown0719/BillingSystem/wiki/Add-Product)
* [Delete Product](https://github.com/abrown0719/BillingSystem/wiki/Delete-Product)
* Update Product
* Billing
* Search
* Stock Statements
* User Handling

# Add Product

When you click the Add Product button on the Home Screen, you will be redirected to the Add product screen. The Products are uniquely identified by the **ID** which is auto-generated and cannot be edited. Fill in the other Details. The **No.s** field when check means that the product is sold in numbers and not weight. When all the details are filled in, click on the **Add** button. If your product is successfull added to the database, the fields will be cleared and the **ID** will be updated.

# Delete Product

When you click on the Delete Product button on the Home Screen, you will be redirected to the Delete Product Screen. In this screen you have to enter the **ID** of the product you want to delete. Then, click on the **Get Product** button to verify the name of the product and click on **Delete** to delete the product.

# Update Product

When you click on the Update Product button on the Home Screen, you will be redirected to the Update Product Screen. In this screen fill in the ID attribute alone of the product whose details you want to update. Then click on the **Get Product** button to get its details. Change the required details and click on the **Update** button to make the changes. If successfully updated, the fields will get cleared.

# Search Product

When you click on the Search Product button on the Home Screen, you will be redirected to the Search Product Screen. Here, fill in the **ID** or the **Name** of the product to search for. If both the fields are filled, the **ID** field will be given more priority and only the products with matching ID will be retrieved. If only the **Name** field is filled, all the record having that name as a substring will be retrieved and displayed.

# Billing

When you click on the Billing button on the Home Screen, you will be redirected to the Billing Screen. Here, fill in the **ID** and the **Qty** fields and click on the get product button to get the details of the product. If the **Qty** is not entered, it will be taken as '1' by default. Click on the **Add** button to add the item to the bill. To delete an item from the bill, click on that item and click on the **Delete** button. Finally, fill in the **Customer's Name and Email** and click on the **Generate** button to the generate the bill. Your **Gmail password** will be requested. This password will be used with the Email ID entered during set up to connect to ```smpt.gmail.com``` for sending emails. The password is not stored. The bill will be stored as a file in the **bills** directory with bill number as the file name. A copy of the bill will be mailed to the customer.

# Stock Statement

When you click on the **Stock Statement** button on the Home screen, you will get a message saying that the Stock statement generation has started. Click on **OK** to start the generation. You will get a message saying that the generation is complete. Keep the application open until you get this message.

# User Handling (Admin only)

When an admin is logged in, an extra button appears on the Home Screen, the **User Handling** button. When this button is clicked, the User Handling Screen is shown. Click on the buttons to perform the corresponding tasks.