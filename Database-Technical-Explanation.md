# Database 

Cloud Firestore/Firebase is a NoSql oriented database, which means that there are no tables with rows and columns that are used to structure the data. Instead the data is stored in a document and these documents are categorised into a collection.

The collections found within the GoCar database consist of admins, car_descrpiton, cars, mail, parking_location and finally users. 

## Collections 

### Admin

The admin collection contains multiple documents that are linked to an admin account for the web application. Fields found within the documents consist of the username and password that an admin would require to log into the web application.

### Cars

The car collection contains multiple documents that are linked to an individual car that is uniquely identified by their registration number since there may be multiple cars with the same field input. The various fields found within each individual document consist of condition, model, leased, parking_location, rate and vehicle_type.  

In addition, the car_description collection uses the model name of the cars as the unique identifier. This collection provides each individual document with displaying the features found within the car model such as camera type, petrol, seat number, etc. 

### Parking_location

The parking_location collection contains each individual parking_location as documents. These documents contain information such as the name of the address, geolocation (latitude and longitude) which is used to accurately display the location with the IOS application and the amount of cars that exist within the parking location.

### Users 

The users collection contains multiple documents that are linked to individual users of the GoCar IOS application. Information that exists within each user document are contactEmail, current transaction, fullName, imageRef, phone number, renting and verfired. Within these documents is another sub collection known as history. This sub collection contains each individual transaction history of the users and information that is stored within each document are amount, carID, carModel, imageRef, return_address, return_date and start_date.

### Mail

Much like the other collections the mail also contain multiple documents that represent an email object. These emails include booking confirmation and verification code that are sent to the users registered email address. 
