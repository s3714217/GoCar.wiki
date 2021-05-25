## 1.1.1 Login Page

![Figure 1](https://user-images.githubusercontent.com/42113257/116393953-a8145480-a865-11eb-9ff6-ad5a0b820ee6.png)
The screenshot above shows the login page for administrators. It will require registering a new administrator account from the master administrator account before they can access the web portal. The administrator should only provide their username and password details to access the web portal.


## 1.1.2 Login Page - Failure validation

![Figure 2](https://user-images.githubusercontent.com/42113257/116393957-a8aceb00-a865-11eb-879d-d863c5f8c7af.png)
The screenshot above shows the login process of an administrator attempting to login with incorrect credentials. If the administrator attempts to login with a username that does not exist, the system will prevent access and alerts the administrator by stating to use an existing username. If both the username and password fields are left empty, the system will prompt the administrator to fill in both fields.


## 1.2.1 Dashboard Page

![Figure 3](https://user-images.githubusercontent.com/42113257/116393958-a9458180-a865-11eb-88d7-9c36684dd706.png)
The screenshot above depicts the dashboard page of the GoCar website. The side navigation bar clearly displays the accessible pages of the website to the administrators. The dashboard displays a variety of information to the administrator, including the summary of stats such as the total number of uses, total cars available and parking locations available.

The notification table shows all users with a “Pending” status and all cars that require maintenance. The pending users are shown on the left column, whilst the cars are shown on the right column. Each row of the cars that require maintenance are accessible links highlighted in light blue colour, as it redirects the administrator to the Edit Car page corresponding to the selected car.

The recent bookings table shows bookings made by users in the past one month. It contains a search bar that enables administrators to search for any specific users or other details, whilst the table headers are sortable to show the information in ascending or descending order. The “More” button on the top right corner of the table will redirect administrators to the User Central page.


## 1.3.1 Car Management Page

![Figure 4](https://user-images.githubusercontent.com/42113257/116393959-a9458180-a865-11eb-9a30-f10c21982a39.png)
The screenshot above displays the Car Management page that shows the complete list of existing cars. Administrators can search for cars using the search bar or sort out any of the columns by clicking on the table headers (Car registration No., Model, etc.) to view the data in ascending or descending order. Administrators can add new cars by clicking on the “New Car” button on the top right corner and will be redirected to the Add New Car page.

Under the “More Action” column, administrators can edit cars by clicking on the “Edit” button and will be redirected to the Edit Car page. Administrators can remove cars by clicking on the “Remove” button and if a car is removed, the Car Management page will reload, and the removed car will not be displayed on the table.


## 1.3.2 Add New Cars Page

![Figure 5](https://user-images.githubusercontent.com/42113257/116393961-a9de1800-a865-11eb-9e43-c704c12b2d16.png)
The screenshot above shows the registration form of adding new cars into the database and all the required details. The page is accessible by clicking on the “New Car” button on the Car Management page.

Administrators can either press “Cancel” to return to the Car Management page, or press “Save” after filling in all the details to add a new car into the database. After pressing “Save”, a confirmation message will appear stating that the new car has been added. Administrators can either add another new car into the database or return to Car Management page to view the updated list of cars.


## 1.3.3 Adding New Cars - Failure Validation

![Figure 6](https://user-images.githubusercontent.com/42113257/116393962-aa76ae80-a865-11eb-830e-4b4c9edf5d58.png)
The screenshot above shows the process of an administrator attempting to add a new car with both incorrect and missing input fields. As a result, the system will prevent the administrator from adding a new car into the database and will alert them by providing appropriate error messages.


## 1.3.4 Edit Car Page 

![Figure 7](https://user-images.githubusercontent.com/42113257/116393966-ab0f4500-a865-11eb-9a35-3778d9be1403.png)
The screenshot shows above shows the form of editing cars and all the required details. The page is accessible by clicking on the “Edit” button under the “More Actions” column on the Car Management page. 

Administrators can either press “Cancel” to return to the Car Management page, or press “Save” after editing the details of the car. After pressing “Save”, a confirmation message will appear stating that the car has been updated and the administrator will be redirected back to the Car Management page. 


## 1.3.5 Edit Car Page - Failure Validation

![image](https://user-images.githubusercontent.com/42113257/118748206-c7b7ff00-b89e-11eb-8479-aaf123dcdccd.png)

The screenshot above shows the process of an administrator attempting to edit a car with a missing input field. As a result, the system will prevent the administrator from adding a new car into the database and will alert them by providing appropriate error messages.


## 1.4.1 Parking Management Page

![Figure 8](https://user-images.githubusercontent.com/42113257/116393971-ab0f4500-a865-11eb-97ba-e4c49f945118.png)
The screenshot above displays the Parking Management page that shows the complete list of existing parking locations. Administrators can search for parking locations using the search bar or sort out any of the columns by clicking on the table headers (Address, Location, etc.) to view the data in ascending or descending order. Administrators can add new parking by clicking on the “New Parking” button on the top right corner and will be redirected to the Add New Parking Location page.

Under the “More Action” column, administrators can remove cars by clicking on the “Remove” button and if a parking location is removed, the Parking Management page will reload, and the removed parking location will not be displayed on the table.
 

## 1.4.2 Adding New Parking Location Page

![Figure 9](https://user-images.githubusercontent.com/42113257/116393974-aba7db80-a865-11eb-8b85-ceb780242e17.png)
The screenshot above shows the registration form of adding new parking locations into the database and all the required details. The page is accessible by clicking on the “New Parking” button on the Parking Management page.

Administrators can either press “Cancel” to return to the Parking Management page, or press “Save” after filling in all the details to add a new parking location into the database. After pressing “Save”, a confirmation message will appear stating that the new parking location has been added and will be redirected back to the Parking Management page with the updated list of parking locations.


## 1.4.3 Adding New Parking Location Page – Failure Validation

![Figure 10](https://user-images.githubusercontent.com/42113257/116393980-ac407200-a865-11eb-9f21-131b2f819acc.png)
The screenshot above shows the process of an administrator attempting to add a new parking location with both incorrect and missing input fields. As a result, the system will prevent the administrator from adding a new parking location into the database and will alert them by providing appropriate error messages.


## 1.5.1 User Central Page

![Figure 11](https://user-images.githubusercontent.com/42113257/116393982-ac407200-a865-11eb-93ce-d58e7f01c866.png)
The screenshot above displays the User Central page that shows the complete list of existing users. Administrators can search for users using the search bar or sort out any of the columns by clicking on the table headers (User ID, Name, etc.) to view the data in ascending or descending order. 

Under the “More Action” column, administrators can verify users by clicking on the “Verify” button and if a user verified, the User Central page will reload, and status of the user will change to “Verified”. Administrators can view user details by clicking on the “View” button which will redirect them to the View User page.


## 1.5.2 User Central Page - Master Administrator Account

![Figure 13](https://user-images.githubusercontent.com/42113257/116393988-ad719f00-a865-11eb-92b8-4c90ae15fac6.png)
The screenshot above displays the User Central page when accessed using the master administrator account. The master administrator can search for users using the search bar or sort out any of the columns by clicking on the table headers (User ID, Name, etc.) to view the data in ascending or descending order. 

Under the “More Action” column, the master administrator can verify users by clicking on the “Verify” button and if a user verified, the User Central page will reload, and status of the user will change to “Verified”. Administrators can view user details by clicking on the “View” button which will redirect them to the View User page. 

Lastly, the master administrator can remove any users by clicking on the “Remove” button and if a user is removed, the User Central page will reload, and the removed user will not be displayed on the table.


## 1.5.3 View User Page

![Figure 12](https://user-images.githubusercontent.com/42113257/116393985-acd90880-a865-11eb-849c-e59729f78d58.png)
The screenshot above displays the View User page that shows the complete list of details affiliated with the viewed user. Administrators can view various information such as their personal details, billing details and booking history. Administrators can return to the User Central page by clicking on the “Back” arrow.


## 1.6.1 Admin Management Page

![Figure 14](https://user-images.githubusercontent.com/42113257/117744377-e4738780-b24b-11eb-8a8f-68fdef3ebaa6.png)
The screenshot above displays the Admin Management page that shows the complete list of existing administrators. Administrators can search for administrators using the search bar or sort out the column by clicking on the table headers (Username) to view the data in ascending or descending order. Administrators can change their password by clicking on the “Change Password” button on the top right corner and will be redirected to the Change Password page.


## 1.6.2 Change Password Page

![Figure 15](https://user-images.githubusercontent.com/42113257/116393990-ad719f00-a865-11eb-8cb7-aabbe601d2aa.png)
The screenshot above shows the registration form of changing the administrator’s password into the database and all the required details. The page is accessible by clicking on the “Change Password” button on the Admin Management page.

Administrators can either press “Cancel” to return to the Admin Management page, or press “Save” after filling in all the details to add a new parking location into the database. After pressing “Save”, a confirmation message will appear stating that the password has been changed and will be redirected back to the Admin Management page.


## 1.6.3 Change Password Page – Failure Validation

![Figure 16](https://user-images.githubusercontent.com/42113257/116393992-ae0a3580-a865-11eb-8151-44bca89e1fbf.png)
The screenshot above shows the process of an administrator attempting to add change their password with both incorrect and missing input fields. As a result, the system will prevent the administrator from changing their password into the database and will alert them by providing appropriate error messages.


## 1.6.4 Admin Management Page - Master Administrator Account

![Figure 17](https://user-images.githubusercontent.com/42113257/116393994-aea2cc00-a865-11eb-963b-6b7745222def.png)
The screenshot above displays the Admin Management page when accessed using the master administrator account. The master administrator can search for administrators using the search bar or sort out the column by clicking on the table headers (Username) to view the data in ascending or descending order. The master administrator can add new administrators by clicking on the “New Admin” button on the top right corner and will be redirected to the Add New Admin page.

Under the “More Action” column, the master administrator can edit administrators by clicking on the “Edit” button which will redirect them to the Edit Admin page. The master administrator can remove any administrators by clicking on the “Remove” button and if an administrator is removed, the Admin Management page will reload, and the removed administrator will not be displayed on the table.


## 1.6.5 Add New Admin Page
 
![Figure 18](https://user-images.githubusercontent.com/42113257/116393998-aea2cc00-a865-11eb-82a6-0dbd2cc3bbd0.png)
The screenshot above shows the registration form of adding new administrators into the database and all the required details. The page is accessible by clicking on the “New Admin” button on the Admin Management page.

Administrators can either press “Cancel” to return to the Admin Management page, or press “Save” after filling in all the details to add a new administrator into the database. After pressing “Save”, a confirmation message will appear stating that the new administrator has been added and will be redirected back to the Admin Management page with the updated list of administrators.


## 1.6.6 Edit Admin Page

![Figure 19](https://user-images.githubusercontent.com/42113257/116393999-af3b6280-a865-11eb-8ab0-757ea9966108.png)
The screenshot above shows the registration form of editing an administrator’s password into the database and all the required details. The page is accessible by clicking on the “Edit” button on the Admin Management page when accessed by the master administrator. 

The master administrator can either press “Cancel” to return to the Admin Management page, or press “Save” after filling in all the details to edit an administrator into the database. After pressing “Save”, a confirmation message will appear stating that the administrator’s account has been edited and will be redirected back to the Admin Management page.


## 1.6.7 Edit Admin Page - Failure Validation

![Figure 20](https://user-images.githubusercontent.com/42113257/116393949-a6e32780-a865-11eb-941e-df4391a39537.png)

The screenshot above shows the process of the master administrator attempting to edit an administrator’s account with an incorrect input field. As a result, the system will prevent the master administrator from editing and will alert them by providing appropriate error messages.