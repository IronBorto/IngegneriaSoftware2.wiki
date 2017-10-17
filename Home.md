

# Team Role
* **Adriano Bucella** (174313): Frontend.
* **Carlo Toniatti** (176140): Backend.
* **Luca Zappini** (180276): Backend.
* **Michele Bortolotti** (177959): Frontend.
* **Sebastian Fleaca** (170735): Graphics and Database-management.


# Main Features
There are four searching categories:
* **"Place":** in this section our web-app try to detect the location of the picture's subject. We suggest to insert mainly landscapes and cities.
* **"Important People":** in this section our web-app try to detect the person in the picture. Obviously it works better with well-known people.
* **"Work of Art":** in this section our web-app try to detect artworks in the picture. We suggest to insert paintings, buildings, monuments, statues and sculptures.
* **"Animal":** in this section our web-app try to detect animals in the pictures. We suggest to insert just animals.

# Components
### Google Cloud Vision API:
[Google Cloud Vision API](https://cloud.google.com/vision/) enables developers to understand the content of an image by encapsulating powerful machine learning models in an easy to use REST API. It quickly classifies images into thousands of categories (e.g., "sailboat", "lion", "Eiffel Tower"), detects individual objects and faces within images, and finds and reads printed words contained within images. <br>
You can build metadata on your image catalog, moderate offensive content, or enable new marketing scenarios through image sentiment analysis. Analyze images uploaded in the request or integrate with your image storage on Google Cloud Storage.
### Google Knowledge Graph Search API:
The Knowledge Graph Search API lets you find entities in the [Google Knowledge Graph](https://www.google.com/intl/bn/insidesearch/features/search/knowledge.html). The API uses standard schema.org types and is compliant with the JSON-LD specification. 
It gives us all the data to give to the user the most satisfying details of the subject of the picture.
### AngularJS: 
HTML is great for declaring static documents, but it falters when we try to use it for declaring dynamic views in web-applications. AngularJS lets you extend HTML vocabulary for your application. The resulting environment is extraordinarily expressive, readable, and quick to develop. <br>
We decided to use it for its simplicity in including HTML and JS code, in addition to be one of the most used web-programming framework.  

# Plan
### Organization:
First of all, we will develop our web-app in two main workflows: 
* The backend will try to analyse the Google APIs, that we will use, and understand how to extrapolate the needed data from the results of the APIs (from the json files). 
* The frontend will provide an HTML web-site using a perceptive design, with simple and clear interface, that initially will be static. <br>

In the second phase the two workflows will merge into a dynamic web-site and integrate all the features in a material design.

### Branching strategy:
The two workflows will work on two different branches until they reach their purpose. Then we will merge them into master branch.