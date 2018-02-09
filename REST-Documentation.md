# Welcome to REST Documentation
> The aim of this document is to outline the different endpoints of our REST API and how to interact with them. The sections below are divided first by the endpoint, then the different methods available.

1. `/captures`

      `GET`

         The get documentation goes here.

      `POST`

         To post a capture, the body of the request must have 3 attributes: name, start, and end.
         * `name` is a string identifier for the capture
         * `start` is a date time in the format "YYYY-MM-DD HH:MM:SS". This specifies when the capture should begin. It isn't functional at the moment but a start date is still required.
         * `end` is a date time in the format "YYYY-MM-DD HH:MM:SS". This specifies when the capture should end. It isn't functional at the moment. It is not required and may be replaced with null if opting not to submit an end date.
         ```
         {
            name: "myCapture1",
            start: "2017-11-02 12:00:00",
            end: null
         }
         ```

   * `/capture/:id`

         `GET`

            The get documentation goes here.

         `PUT`

            The put documentation goes here.

      * `/capture/:id/stop`

         `POST`
            To stop a capture, just replace the request parameter `:id` with a valid id and an empty body. The result of stopping a capture is a capture log written to S3.

2. `/replays`
3. `/environments`
      `POST`
         To post an environment, the body of the request must have 9 attributes:
         * `accessKey` is the IAM user's access key the user uses to access their AWS resources
         * `secretKey` is the IAM user's secret access key the user uses to access their AWS resources
         * `region` is the AWS region where the user stores their AWS resources
         * `bucket` is the S3 bucket the user specifies that allows MyCRT to store capture workloads and metrics
         * `dbName` is the name of the database associated with the environment
         * `host` is the address of the database associated with the environment 
         * `user` is the username for basic auth of the database associated with the environment
         * `pass` is the password for basic auth of the database associated with the environment
         * `envName` is what the user wants to name their environment
         All attributes are required for the API.
        