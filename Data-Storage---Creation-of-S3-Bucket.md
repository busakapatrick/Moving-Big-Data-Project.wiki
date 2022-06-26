Creating this is a simple process that requires following the following steps:
 Use the following naming convention when creating your S3 bucket within this step: "de-mbd-predict-{firstname}-{lastname}-s3-source". For example, if you were named Dora Explorer, your configured name would be "de-mbd-predict-dora-explorer-s3-source."

Create an S3 bucket that will be used for the pipeline to store source data, processing scripts, and log files.
To accommodate various pipeline elements, create the following folder structure in your S3 bucket:

 ├── CompanyNames
 ├── Logs
 ├── Output
 ├── Scripts
 └── Stocks
Upload the downloaded .csv files to the Stocks/ folder. Note that this upload may take some time due to the number of files involved in the process.

Upload the top_companies.txt file into the CompanyNames/ folder.

