# Motivation
This is our project for '[Software Engineering 2](https://sites.google.com/a/unitn.it/software-engineering-ii---designing-applications-that-matter/project)' course, taught by prof. Casati. <br>
We decided to build a web-app called "Where have I seen this before?" based mainly on the Google Cloud Vision API, which is an API that analyses pictures and give us a lot of data on that picture.
So our app is develop to understand the results from the API and gives to the user the needed information;
this service is intended for everyone, with no age, sex or occupation restrictions.
In order to provide a perceptive design, we outlined a simple and clear interface, only made by four buttons (one per category).
Nowadays people lives in close contact with pictures (e.g. on Facebook, Instagram, etc.), therefore our web-app is a useful tool to figure out what's the subject of the picture and it gives the most important information about it.

# User Stories

# Main Features
There are four searching categories:
* **"Place":**
* **"People":**
* **"Work of Art":**
* **"Animal or Plant":**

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