# Introduction

This application is used by our industry partner SumUp to enhance information about possible leads collected at their sign-up website. This enhanced data is then used to predict the possible value that lead could bring to SumUp using a machine learning model. The application is split into two major parts, namely the base data collector (BDC) and the estimated value predictor (EVP).

# Base Data Collector

## General Description

This component is used to enhance data on possible client leads. The initial data of leads only includes the first and last name of the lead, the phone number of the lead, the lead's email address, and the lead's company name. This data is not sufficient to predict the lead's value, hence this component is supposed to query multiple data sources, including various APIs to enhance the provided lead data.

## Desing

The different data sources are organised as `steps` in the program. Each `step` extends from a common parent class and implements methods to validate that it can run, perform the data collection from the particular source and perform clean up and statistics reports for itself. These steps are then collected in a `pipeline` object sequentially performing the `steps` to enhance the given data with all chosen data sources. The data sources include:

- inspecting the possible custom domain of the email address
- retrieve multiple data from the Google Places API
- analyze the sentiment of Google reviews using GPT
- inspect the surrounding areas of the business using the Regional Atlas API

## Data Storage

All data for this project is stored in CSV files in the client's AWS S3 storage. The files here are split into three buckets. The input data and enhanced data are stored in the events bucket, preprocessed data ready for use of ML models is stored in the features bucket and the used model and inference is stored in the model bucket.

# Estimated Value Predictor

This component is used to predict the possible value a given lead might give to SumUp. The EVP includes an ML model that can perform regression to predict the lead value. The model is trained on confidential data from SumUp and cannot be shared with the general public. It also transforms the output of the BDC into feature vectors that can be used for prediction by the ML model. The used ML model can easily be swapped out to accommodate for a quick testing and exploration phase on which model might perform best. Feature vector creation is not yet possible in this application as the focus for the mid-project release was a stable data collection phase.