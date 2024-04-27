This project consist in sending an LLM the contents of a log file for the reocuring and summary od them. It was developed through a FLASK app for the information processing and the use of AI from Google called GEMINI.In this wiki you'll find 3 high level diagrams, one showing the deployment of the app were we find its structure, C4 that shows 4 levels of abstracti0on of the app and one secuence were we find the flow of the app.

# Observations:

## 1- 
The app was run and the prompts that were proposed do in fact provide the required information, however in the deployment stage, due to a likely incorrect installation of the Google AI required libraries the service does not work correctly

## 2-
Why not OpenAI?, Due to unforeseen circumstances there was an inconvenience with the free tier of the OpenAI API. It appears that the credits assigned to each account have an expiration day from the accounts creation so it was decided to use the Google AI API

