## Backend

Some important development notes:

### Genral
* The backend was implemented using Flask
* We have used MySQL as our database. 
* TensorFlow Keras was used for model code generation and execution
* The application as of now is only designed to be used by a single user.
* The backend of the project consists of several http routes and one socket-based route (for code execution). 
* Mainly, there are 3 types of routes, they are:
  * code execution routes (dlmodel)
  * code auto-generation routes (template_manipulation)
  * pre-processing routes (data_preprocessing)

### Code auto-generation and execution

* As of now, Tensormap is only capable of auto-generating python code.
* We have used 3 template files to aid with code auto-generation, one for each experiment type: Binary Classification, Multiclass Classification and Regression
* The different metric types needed for each of these experiments were also implemented:
  * For classification: f1 score, precision, recall and accuracy
  * For regression: RMSE, MSE and MAE
* The model generation when executing the model is done by constructing a Keras compatible JSON using 
This [Keras function](https://www.tensorflow.org/api_docs/python/tf/keras/models/model_from_json).
* This [link](https://docs.google.com/document/d/1Qyt8MBwkMPYhGnJpYs9e6QZ5QlLYrgfYfK4z0Catg_0/edit?usp=sharing) includes the JSON structures required by the code autogeneration routes. This will help in linking routes that are not properly linked to the frontend yet (eg: like experiment creation and deletion routes which should originally fire at user authentication). I have also included the limitations that were implemented. These limitations will be validated from the backend. JSON structures of other routes are not included as all of them have been already linked to the frontend.
* For every change in the frontend model creation workspace the relevant code generation route will be called to either create layer, edit layer, delete layer, edit experiment configurations (like the batch size, the number of epochs and etc).
* Layer creation is limited to dense layers as of now but can be extended to handling any type of layer.

### Pre-processing

* This element only accepts CSV data
* As of now, the pre-processing element in the project is capable of only handling regression-based CSV manipulations.

**NOTE:** You will notice 2 empty folders named "user_template" and "dataset" in the project structure, do not remove those folders as the user's code template and the uploaded data csv will be saved in those respective folders.

### Database

* This consists of 4 tables:
  * code_layers: consists of all Keras code segments needed for code auto-generation and Keras model creation (from JSON).
  * template_copies: holds the current auto-generated code template.
  * user_template_index: holds the file line number of all the important code segments in the Keras template to aid in code auto-generation.
  * dataset: contains information relating to the uploaded dataset

