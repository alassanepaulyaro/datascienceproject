# Here's a Data Science project structure, GitHub repository, and environment

### Workflows--ML Pipeline

1. Data Ingestion
2. Data Validation
3. Data Transformation-- Feature Engineering,Data Preprocessing
4. Model Trainer
5. Model Evaluation- MLFLOW,Dagshub

## Workflows

1. Update config.yaml
2. Update schema.yaml
3. Update params.yaml
4. Update the entity
5. Update the configuration manager in src config
6. Update the components
7. Update the pipeline 
8. Update the main.py

### Connect to DagsHub for model Evaluation

Here are the steps to connect your project datascienceproject from your Git repository to DagsHub:

Step 1: Log in to DagsHub

Go to https://dagshub.com and log in to your account. If you don't have an account, create one by clicking on "Sign up".

Step 2: Create a new repository on DagsHub

Click on the "New Repository" button and select the option to connect to a Git repository. This will create a new repository on DagsHub that is linked to your existing Git repository.

Step 3: Link your Git repository to DagsHub

Follow the prompts to link your Git repository to DagsHub. This will allow you to synchronize your code changes between the two platforms.

Step 4: Configure DagsHub settings

On the page of your DagsHub repository, click on the "Remote" tab at the top of the page. Then, click on "Experiments" and copy the MLflow tracking remote URL.

Next, click on "Data" and select DVC. You can copy your access token from this page.

Step 5: connection to mlflow

To connect to MLflow, you will need to fill in the following information :

>MLFLOW_TRACKING_URI: paste the MLflow tracking remote URL that you copied in Step 4
>MLFLOW_TRACKING_USERNAME: enter your DagsHub username
>MLFLOW_TRACKING_PASSWORD: enter your DagsHub access token (which you copied in Step 4)

Step 6: Model Evaluation
After running your code, follow these steps to evaluate your model:

Evaluate Model Performance

1. Go to your project datascienceproject on DagsHub.
2. Click on the "Experiments" tab.
3. You will see information related to model evaluation, including metrics and performance metrics.
4. To see more detailed information, click on the "Go to MLflow UI" button.
5. This will take you to the MLflow UI, where you can view more detailed information about your model's performance, including:

    - Model metrics (e.g. accuracy, precision, recall)
    - Model parameters
    - Model artifacts (e.g. model weights, biases)
    - Experiment history (e.g. previous runs, hyperparameter tuning)

By following these steps, you can evaluate the performance of your model and gain insights into how to improve it.

Step 7: Training and Predictions

1. After running the Python file app.py, you will see the following URL in the console: http://127.0.0.1:8080.
2. Open the index page in your browser by navigating to the above URL.
3. Before making predictions, you need to train the model:
    - Visit http://127.0.0.1:8080/train to train the model.
    - Once the training process is successful, a confirmation message will appear.

4. After training, return to the index page, fill in the required information in the form, and click the Predict button to make predictions.