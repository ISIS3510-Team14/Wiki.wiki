<div align="center">
  <img src="https://github.com/user-attachments/assets/a86f06de-727b-4a93-83be-21ee35cbeee3" width="400" />
</div>


#  Business questions (BQs)

### Type 1:   

- How often are users experiencing longer loading times when accessing the camera verification feature?
It's type 1 because is related to the performance of the app, related to the time expected to access the certain feature.


### Type 2:

- What are the closest recycling places?: It’s type 2 because the user is going to interact with the map displayed on the app. It's a type 2 question because it directly enhances the user experience by facilitating interaction with the app's map to find nearby recycling locations.
 
- What is the average time it takes for a user to scan an object and get the right recommendation?: It's a type 2 question because it directly improves the user experience by measuring and optimizing the efficiency of the scanning process in the app.

### Type 3:

- How much time does the user spend on the the camera section (taking the picture and uploading it in the app)?: This is type 3 because it focuses on the functionality of taking the picture while recycling and knowing if it must be improved 

- How frequently does someone consult the recycle map section to locate the recycling points?: This is a type 3 question as the feature might be upgraded to be more appealing for the user.

### Type 4: 

- What is the most visited location to recycle on campus?: This is type 4 because it focuses on knowing which are the strategic locations on campus that students use more. By knowing this, the university can improve the location’s characteristics.


# Analytics  pipeline(AP)
![analytics pipeline drawio (2)](https://github.com/user-attachments/assets/36a4bcae-bc9f-48e4-a80d-e66e92b7b11d)

1. **Create - Data Collection**
Data from user interactions, apps, or sensors is gathered. This step emphasizes collecting raw data from multiple sources, such as location information using Google Maps/Apple Maps API, user behavior in the app (Auth0), and temporary storage in Firebase. The key here is gathering unprocessed data, which forms the foundation for analysis. In scalable pipelines, this phase can use batch or streaming processes for continuous data flow.

2. **Process - Data Transformation**
In this stage, collected data is cleaned and transformed using tools like Google DataPrep or the ChatGPT API for object classification. Processing is crucial in transforming raw data into a structured format that can be used for further analysis. Scalable pipelines often handle these tasks in distributed systems, ensuring real-time processing of large volumes of data, a concept reflected in this step’s usage of external APIs and preprocessing techniques.

3. **Store - Data Storage**
After processing, the structured data is stored in Google Cloud or Firebase for further use. Long-term storage solutions are vital to maintaining data accessibility for future use or analysis. Scalable data pipelines typically rely on distributed storage systems that can handle large volumes of data efficiently and securely, allowing scalability as data grows.

4. **Analyze - Data Analysis**
With the stored data, tools like Google BigQuery are used to analyze patterns, calculate averages, and count relevant events. The analysis stage of a data pipeline allows for generating insights, performing complex queries, or machine learning model evaluations. In scalable pipelines, distributed computing systems analyze data in parallel, making sure data is analyzed rapidly and efficiently.

5. **Use - Data Presentation**
Results are presented to users via platforms like PowerBI or Excel, offering visualizations or dashboards to convey insights. Scalable pipelines ensure that data visualizations and reporting systems handle increasing user demands or larger datasets by integrating with tools like PowerBI, providing easy-to-interpret results for end-users. This part is crucial for user interaction and decision-making based on the analytics provided.


# Architectural  design  (AD)

## Flutter (Dart)

### Clean Architecture (MVVM)

**What is clean architecture?**
 
Clean Architecture is a widely adopted architectural pattern in software engineering, designed to organize code in a way that separates different concerns into distinct layers. It aims to structure software systems with a strong focus on maintainability, flexibility, and independence from external factors like frameworks or databases.

At the core of Clean Architecture is the concept of organizing code into concentric circles, with the innermost circles containing the business logic and domain objects, free from any dependencies on external systems. This separation allows the core logic to remain unaffected by changes in the outer layers, such as user interfaces, infrastructure, or databases. In other words, the business logic stands at the center, and any specific technologies or frameworks are kept on the outer circles, ensuring that the core of the application remains stable and adaptable.

One of the key benefits of Clean Architecture is the flexibility it provides in terms of technology. You can delay decisions about which frameworks, databases, or other tools to use until later in the development process, allowing you to focus on building the essential business rules and policies first. The outer layers, which handle the implementation details like the user interface or database access, are then built to support these core policies.

Clean Architecture divides a system into two major components: policies and details. The policies refer to the business rules and procedures that guide the system's behavior, while the details refer to the specific implementations needed to carry out these policies, such as database interactions or user interface code.

![Clean Architecture](https://github.com/user-attachments/assets/d5cc8268-3d4b-4dd6-86bd-f0578eb4f127)


## iOS (Swift)

# List of implemented features (IF)

### Campus Recycling Map:

* An interactive map that highlights the locations of recycling bins and other waste disposal points across the campus.
* Users can find the nearest recycling bin, promoting convenience and accessibility.

### App authentication

* An interactive GUI that allows the user to log in and log out of the app using Auth0. 

### Verification through Camera:

* Image recognition feature that uses the phone’s camera to verify that users are properly recycling.
* Users must scan their recycling actions, and points are only awarded after successful verification, ensuring accountability.