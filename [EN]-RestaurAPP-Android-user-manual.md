In this User Manual you will be able to see an explanation of the available functions of the RestaurAPP Android application, as well as view all its screens, their use and all the options they provide us.

## Login Screen
<p align="center">
   <img src="https://raw.githubusercontent.com/DavidAntunezPerez/RestaurAPP_Android/master/images/sign_in_page.png" width="35%" align="center">
</p>

This is the screen that we will see the first time we start the application. In it, a login process is carried out, which is possible both with a Google account and with your email and password. The login has a validation that will notify the user when the login information presents an error (either because there is no Internet connection, because the credentials are not valid...). Also add that for the login with Google you can use any Google account, if the Google account was not registered in the application, the registration and access is automatic.

In addition, this screen allows the option of changing the language, between English or Spanish, in the button on the top right of the white box, when pressed, a menu will be displayed where we can select a language and it will change automatically.
<p align="center">
    <img src="https://raw.githubusercontent.com/DavidAntunezPerez/RestaurAPP_Android/master/images/change_language_signin.png" width="35%">
</p>
Finally, if we do not have an account yet, and we do not have a Google account, we can click on the bottom text to access the registration screen.

## Registration Screen
<p align="center">
    <img src="https://raw.githubusercontent.com/DavidAntunezPerez/RestaurAPP_Android/master/images/sign_up_page.png" width="35%">
</p>
This screen is useful when we want to create a new email account and password.
Like the login page, it has the option to change the language. And, with a validation that will guide the user to be able to create an account in case the data they have added is incorrect or has a defect.

Also, it has a button to be able to see the password you are typing, and thus guide the user so that they do not get confused.
When you create a new account, you will be directed to the next part of the application, just like if you log in.

## Application once registration is done
When logging into the application, the user will access a lower bar where they can choose between three options:
- Order creation pages
- Order display pages
- Settings page

Each one is intended for a functionality that we will see in the following sections of the guide.

## Order creation pages

### Table Selection Screen

<p align="center">
    <img src="https://raw.githubusercontent.com/DavidAntunezPerez/RestaurAPP_Android/master/images/create_page.png" width="35%">
</p>

This is the first screen for creating an order, the first thing a waiter must do is select the table where the order is going to be taken.
This screen takes the tables created in the [hybrid application](https://github.com/alecueto/restauraap) and their data, number and additional information.

When the waiter knows which table he is going to serve, he just has to click on it to access the next screen.

### Dish Selection Screen

<p align="center">
    <img src="https://raw.githubusercontent.com/DavidAntunezPerez/RestaurAPP_Android/master/images/create_com_page.png" width="35%">
</p>

Once the table is selected, we will be ready to create an order.
The lower bar now shows a menu that includes data such as the total price of the order, and two buttons, the button for more options and the button to create an order, which we will see next.

In the upper area we can see the button to go back to the main area of the application, and the table number for which we are taking the order.

In the central area we will see the list of dishes created with the [hybrid application](https://github.com/alecueto/restauraap), these dishes will be selected according to the client's personal taste and will be added to the order. It will not be possible to create an order without added dishes.

Below the table number we can see a search bar, this will allow us to filter by the dish desired by the client and facilitate and speed up the creation of the order.

<p align="center">
    <img src="https://raw.githubusercontent.com/DavidAntunezPerez/RestaurAPP_Android/master/images/create_com_search_function_page.png" width="35%">
</p>

Once the dishes have been selected, we can press the brown button with a plus symbol (+) to create the order if we wish.

If we want to add or modify information in the order, we can press the button with the three points or the button for more information.
This button will open a menu of options to contribute to the order before its creation.

<p align="center">
<img src="https://raw.githubusercontent.com/DavidAntunezPerez/RestaurAPP_Android/master/images/create_com_more_page.png" width="35%">
</p>

The more information menu of the command allows us to:
- See the dishes that we have currently added to the order.
- Delete the dishes already added to the order with the red button.
- Add additional information to the command, title and description.

Once we have provided all the information, it is enough to press the button to create command (+) so that it is generated without problem.

If the command title or description boxes are empty, these values will be shown later as Command without title and without added description respectively, we can modify these fields later on the command editing page, but for this we will have to access the page command list.

## Command listing pages

### Command list screen

<p align="center">
<img src="https://raw.githubusercontent.com/DavidAntunezPerez/RestaurAPP_Android/master/images/list_page.png" width="35%">
</p>

If we press the central navigation button, we will access the command list page. On this page we can see all the orders already created in this restaurant, as well as filter them as happened in the creation of orders. In each order we can see title, description, table number, and total price of each order.

<p align="center">
<img src="https://raw.githubusercontent.com/DavidAntunezPerez/RestaurAPP_Android/master/images/search_function_list_page.png" width="35%">
</p>

If we want to delete a command, we must hold down one of these for a while so that a menu with the delete button is displayed.

<p align="center">
<img src="https://raw.githubusercontent.com/DavidAntunezPerez/RestaurAPP_Android/master/images/delete_function_page.png" width="35%">
</p>

By clicking on delete, another menu will open to confirm the choice.

<p align="center">
<img src="https://raw.githubusercontent.com/DavidAntunezPerez/RestaurAPP_Android/master/images/delete_popup_function_page.png" width="35%">
</p>

By clicking on delete, the command will be permanently deleted both locally and from the Firebase database.

If what we want is to access more information or other functionalities of the application related to a specific command, we must click on the command with a normal press on the command of our choice, this will change the screen to the command display.

### Command display screen

<p align="center">
<img src="https://raw.githubusercontent.com/DavidAntunezPerez/RestaurAPP_Android/master/images/list_view_page.png" width="35%">
</p>

This is the command display screen, here we can see the command that we have selected in greater detail.
We have both table number, title, description, total price and also a list of dishes that are the dishes that have been added to that order, together at their respective price.

At the top, we have three buttons, which we will analyze from left to right:
- Export to .CSV button: Using this button will generate a JSON file with the command information, which will be collected by a Pyhon script executed using Chaquopy that will take the data from that JSON and generate a .CSV file using a Panda DataFrame. In other words, this button will be used to generate a .CSV file that will be later downloaded where the account of the customer who has requested that order will be displayed. This will save time and paper for both the customer and the restaurant.

![command_example](https://github.com/DavidAntunezPerez/RestaurAPP_Android/assets/91873698/7472cb88-9935-4d77-b459-f76c3856a7e1)

- Command edit button: This button will take us to the next screen, the command editing screen, which we will talk about later.

- Close button: This button closes the command display screen and will open the command list screen again to return to all commands.

### Command editing screen

<p align="center">
<img src="https://raw.githubusercontent.com/DavidAntunezPerez/RestaurAPP_Android/master/images/list_edit_com_page.png" width="35%">
</p>

When clicking on the edit command button, another screen will open, this screen is designated for editing the information of a command.
In this screen we can see the data from the previous screen in editing boxes. Both the table number and the total price are only display data, but we can change the title and description of the order in their respective boxes and press the save button to apply the changes.

We also have a button on the top right that returns us to the order display page.

Once we press save, the changes will be applied and we will return to the command list page.

## Settings Screen

Finally, we have the option to navigate to the settings screen, on this screen you can edit certain information about the restaurant, as well as change its profile image and also the language.

<p align="center">
<img src="https://raw.githubusercontent.com/DavidAntunezPerez/RestaurAPP_Android/master/images/settings_page.png" width="35%">
</p>

On this screen, we have three fields with information that we can change to our liking, the information is the name of the restaurant, its description and the location of the restaurant. In addition, we can choose a language between the two currently available (English and Spanish).

Once we have selected and changed the fields to our liking, clicking on settings will change these values automatically.

Another important function is to change the profile image of the restaurant. When accessing the first time, we see the default image of the application designated to a restaurant. We can change this image by pressing the edit button located in the lower right corner of it.

Pressing this button will open a window with three options to edit our image:

<p align="center">
<img src="https://raw.githubusercontent.com/DavidAntunezPerez/RestaurAPP_Android/master/images/select_image_page.png" width="35%">
</p>

- Choose an image from the gallery

- Take a picture with the camera

- Delete current image and return to default image

With the first option, you will access the gallery of your device, where you can select an image to your liking (maximum 5MB) and when you select it, it will be automatically loaded as the restaurant's profile image.

With the second option, you will be required to allow the use of your device's camera to capture an image

<p align="center">
<img src="https://raw.githubusercontent.com/DavidAntunezPerez/RestaurAPP_Android/master/images/camera_permission_page.png" width="35%">
</p>

In case we select the option to deny permissions, the next time you select this option you will be asked to access the settings to give access permissions to the camera

<p align="center">
<img src="https://raw.githubusercontent.com/DavidAntunezPerez/RestaurAPP_Android/master/images/camera_permission_denied_page.png" width="35%">
</p>

In case the camera has permissions, you will access the camera of your device, where you can take a photo to your liking, and after pressing accept the image will be automatically uploaded as your restaurant profile image.

<p align="center">
<img src="https://raw.githubusercontent.com/DavidAntunezPerez/RestaurAPP_Android/master/images/camera_takepicture_page.png" width="35%">
</p>

Finally, we have the Close session button in the upper right corner, with this button we can close our current session to return to the login screen and, if we want, access with another account.