# Summary
The project is utilized through two distinct applications; the website catered for administrators and the iOS application targeted at the users. The website displays the necessary information stored in the database, whilst the iOS application enables users to rent a variety of cars available. 

The website is hosted through Google Cloud Platform, whilst both the website and iOS application share a synchronized database, Cloud Firestore, ensuring that any interactions from the user can be made visible within the website.

# Cloud Service

The cloud platform we use is Google Cloud Platform. Below is a list of services that are used on the platform and their purpose:

* Google App Engine: Hosts the website
* Firebase: Google platform to build web applications and mobile apps (has services and integrates with Google Cloud Platform)
* Firebase Authentication: Authenticates users to login to the iOS application
* Cloud Firestore: A NoSQL database that stores information for both the website and iOS application
* Google Cloud Storage\Firebase Storage: Stores images for the website and iOS application
* Cloud Functions: Used for the iOS application functionally

# Cost and Fees 

Assuming the app is in a production environment: 

* Google App Engine: For the standard F1 instance, exceeding the free tier limits is $0.068 per hour or $48.96 per month
* Firebase: Blaze Plan
* Firebase Authentication: Free, except for Phone Authentication
* Cloud Firestore: 
  * Stored data $0.18/GiB
  * Document reads: $0.06/100K
  * Document writes: $0.18/100K
  * Document deletes: $0.02/100K
* Google Cloud Storage\Firebase Storage: 
  * GB stored: $0.026/GB
  * GB downloaded: $0.12/GB
  * Upload operations: $0.05/10k
  * Download operations: $0.004/10k, 
  * Multiple buckets per project: Free
* Cloud Functions: Invocations: Free up to 2M/month, Then $0.40/million

