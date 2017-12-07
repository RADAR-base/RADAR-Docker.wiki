# Integrate New Apps with Radar Platform
The Radar platform is a healthcare pipeline to obtain clinical and health data from various active and passive sources like questionnaires, wearable devices, phone sensors, etc. The platform is open source and is based on top of [apache kafka](https://kafka.apache.org/) and is built as such to accommodate easy integration of future devices and applications to the platform.
The main components of the system that will be required for integration of new devices are-
1. [Management Portal](https://github.com/RADAR-CNS/ManagementPortal) - This is the central management service of the Radar Platform. It offers services like authorization of different components, Creating and storing info of Subjects, Sources, Studies( or Projects),etc, Creating relationship between different components (like registering a source to a subject), etc. 
2. [Rest Proxy](docs.confluent.io/current/kafka-rest/docs/index.html) - Since the platform is based on [Apache Kafka](https://kafka.apache.org/), we can either send data directly into kafka via a producer or use a rest proxy. This is for sending data into kafka topics through a RESTful interface. This a confluent provided product so we can post data using http requests.
3. [Schema Registry](docs.confluent.io/current/schema-registry/docs/index.html) - The data we send into the platform from our app or device will be converted to [AVRO](https://avro.apache.org/) format before going into kafka topics. For converting our data to avro, Rest proxy needs to know the schema (or format) of the data we are sending. These schemas are stored in the schema registry so that we don't have to send them with each request as this increases the latency.

## Step 1: Get the Access Token from the Management Portal
The access token from Management Portal(MP) is required for authorization across the platform. Without this token, you can neither register your device nor send data into the platform. There are 2 ways in which access token can be obtained from the MP. They are discussed in the following sub-sections
### 1. Get Token by scanning the QR code
This method involves obtaining two tokens. This method is appropriate for applications that need to register themselves to a subject and send data for that subject. Note that this method will only give you access rights for that particular subject. If you need additional rights, then the other method may be more appropriate for your use-case. You can use any available library for scanning the QR code. 
A QR code is available on the Project's page in which the subject is enrolled in. When you select `pair app` option on the subject on the management portal, you will be presented with a menu where you can generate a QR code for your app type. 
![](https://raw.githubusercontent.com/wiki/RADAR-CNS/RADAR-Docker/images/mpview.png)

![](https://raw.githubusercontent.com/wiki/RADAR-CNS/RADAR-Docker/images/qrcode.png)

This QR code contains a refresh token. This refresh token can be used used to query the Management Portal for an access token using the client id and secret as authorization header. The QR code has a JSON structure as shown in the sample below - 

```javascript

{
    "refreshToken" : "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWJqZWN0X2lkIjoxLCJzdWIiOiJzdWItMSIsInNvdXJjZXMiOltdLCJ1c2VyX25hbWUiOiJzdWItMSIsInJvbGVzIjpbInJhZGFyLTE6Uk9MRV9QQVJUSUNJUEFOVCJdLCJpc3MiOiJNYW5hZ2VtZW50UG9ydGFsIiwiYXV0aG9yaXRpZXMiOlsiUk9MRV9QQVJUSUNJUEFOVCJdLCJjbGllbnRfaWQiOiJUSElOQy1JVCIsImF1ZCI6WyJyZXNfZ2F0ZXdheSIsInJlc19NYW5hZ2VtZW50UG9ydGFsIl0sInNjb3BlIjpbInJlYWQiLCJ3cml0ZSJdLCJhdGkiOiIxNDc5MWE1MC1iZjAwLTQ1NDQtOTMzNS03NmI3ZWY4OTExZGYiLCJleHAiOjE1MTEwMTg5NTksImlhdCI6MTUwNTgzNDk1OSwianRpIjoiZmRlNDAzNTMtNzMwNS00NzdjLTgxMjQtM2E5YjNjZjE1ZDMyIn0.FgYCoUJKaeqFOEC6qZNWqwRZWjRhzQBMDhkpLSFvp_FciM4IbjTdILH432gg2Dg7nfZLfGlXTVBY-FrE9-w042Gp5WetfpjdXKmI_6_Fc8LBCHbfmLphs1MfbYDIVR05dSbG-wZeSyFhlpRoQyWn1rAvslVYQsPnPmgGcvXfFCnOXMiagBFjb5oY6ZdzH9OJIyvyZ9PafVJSWAhFwsxY4zQxJKPpOoTnWxXVzvVjLjsvucCDZ7ZVexblgQpIZ3SCGBsnjZpMaL8dklzBiznfjmEqnY6CJmoq1rl2AG-KsJ3RZJi9GJtBjHZsvCOxOUg8W5HX27myKWEjO6vYGsPJ8uOJHqQ9pxKBFtR9tIxZI4q0GV9H01wNXelOY1fFCiMuOzARUBI7nXBe_6xlSzQLaljHfbtvoPkKQlVo0C51NzW2FXbLmbOSWHFnOQELcwvp1ISoHqDqx1U8claro98QoJXIkqfrOZmpwUf-cfgcph57WQ180wDSy2WSDBNwNm2uHZGYOLPDPwjyBL5oWEKBA7EcrvSwdx21UxCaA5DOBOTAR1TLwl4lIgGMBAzfCH3qW4yVt4xS5yXjna5wLeNo59uZSIEenUxG73nfUUfRXZWcLP26JmbYPZQzlNsod-M81WYcJ_MXqwZUqT49q--lclAlZ_PYfCv1BnQ"
}
```
Now, you can request for an access token plus a new refresh token. The access token is used for getting restricted access to components of the platform and the new refresh token can be used to get a new `access token + refresh token` later whenever required. To get these tokens make a POST request like - 
```
POST <management_portal_url>/oauth/token
```
With as content type-
```
application/x-www-form-urlencoded
```
And as body-
```
grant_type=refresh_token&refresh_token=<your_refresh_token>
```
And HTTP Basic Authorization with OAuth client Id and OAuth client secret as the username and password respectively.

The response will be a JSON structure as follows - 
```javascript
{
  "access_token" : "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWJqZWN0X2lkIjoxLCJzdWIiOiJzdWItMSIsInNvdXJjZXMiOltdLCJ1c2VyX25hbWUiOiJzdWItMSIsInJvbGVzIjpbInJhZGFyLTE6Uk9MRV9QQVJUSUNJUEFOVCJdLCJpc3MiOiJNYW5hZ2VtZW50UG9ydGFsIiwiYXV0aG9yaXRpZXMiOlsiUk9MRV9QQVJUSUNJUEFOVCJdLCJjbGllbnRfaWQiOiJUSElOQy1JVCIsImF1ZCI6WyJyZXNfZ2F0ZXdheSIsInJlc19NYW5hZ2VtZW50UG9ydGFsIl0sInNjb3BlIjpbInJlYWQiLCJ3cml0ZSJdLCJleHAiOjE1MDU4Nzg0OTIsImlhdCI6MTUwNTgzNTI5MiwianRpIjoiYWRiMjg1YTQtM2IwZi00NTkzLTg4ZWYtYWQzOTU2NjMwMDdmIn0.K_JbTxd8oQAJmr7yDbUKGkfWWYrOAZI4z6lN_-09nsCinf4atYiC53kGgnClZ4yYdUuPNMpTgRR0slGU8u8CYuWx_A2JBT_hyeQHqWtTh96s4Rd39WljGtKELMDnLR1ojqKi83yFEvQD7Jq83fMc-3KurU5h9CpDiPdw2nmQIFiss0x8i2WJjhYaPY0Ye3nxJueFZfxM6DDUQxIDJL5cZeBcM210trTGzw8VnBkA1V4j2fS_VLyZqGoslmcZYWHKt-dtGr8pa5AASAg2hXhNcVW9AULvq6fkGm6thZxiLSc1c0LcwywgVleSsHHGQYcov4nhaj-DRGXIZecrRggKrCMPyM56DVMxMAtToHZEoC8LZN8s-eDAjWtOQ2U5D5_JYm6_fVBOH-bILpLeNH-xKwB22fA4Fiz4mj21C9bzXk-Jsmk7flgRG86JjFXP0LHriVNUltIG5TK_BwvVJJIiP9k5WrQI3KudOVWMzOYmd19h_ONXudNT0Bxb0ruwhXeAcLPqF4EKr0IiuJeFmGvFUJCOwAlq-698HJptjkvcDQlYrau0Jqe5J170XiQgiOFLvvunYStPdSsWSKaArbQImfBcjG57ALaUqRf4dY6AEf1uZ95qYurV1MLpF36BSwQvZLT8sL5eAySpdMtUvP-CCysLlHuH9LwWm0Q",
  "token_type" : "bearer",
  "refresh_token" : "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWJqZWN0X2lkIjoxLCJzdWIiOiJzdWItMSIsInNvdXJjZXMiOltdLCJ1c2VyX25hbWUiOiJzdWItMSIsInJvbGVzIjpbInJhZGFyLTE6Uk9MRV9QQVJUSUNJUEFOVCJdLCJpc3MiOiJNYW5hZ2VtZW50UG9ydGFsIiwiYXV0aG9yaXRpZXMiOlsiUk9MRV9QQVJUSUNJUEFOVCJdLCJjbGllbnRfaWQiOiJUSElOQy1JVCIsImF1ZCI6WyJyZXNfZ2F0ZXdheSIsInJlc19NYW5hZ2VtZW50UG9ydGFsIl0sInNjb3BlIjpbInJlYWQiLCJ3cml0ZSJdLCJhdGkiOiJhZGIyODVhNC0zYjBmLTQ1OTMtODhlZi1hZDM5NTY2MzAwN2YiLCJleHAiOjE1MTA5MzI1NTUsImlhdCI6MTUwNTgzNTI5MiwianRpIjoiZmViYTcwODItYTFjYS00ZTMwLWFjMjgtYTg5Yjc3YmZjNGM4In0.KFByA27BuS_KWHaimE7U3HJC9fKN1pHIIcSf_C2JOyY6cczjs4ciEoyu16VO7yOteJ6k6XxVCLM9dZFpBOuqy6XnxVQyWML1aKwH2dm5TS4dk8mU38An4x1trJt4vmQLk-v7ORogL388AThg8kk7ef7TA7FqE4NMKqkDMrITEQh1aPE4TBfFc3Y2fuBJ_icLZMna1waLDWZ1eYOPhxp2oSQEt6LT9CvXl3CuI_zStrnZv0LbRi1KqmSRHiMXKLcFRPJEbvn8xNf73SGZUpWyi4fg1ELuahtmqJcZYkppeDrKBbscLyu28YIQM5vMEYaIoTQ9M97zqz9zwiIxIZxG0IOuu-0-lSTV71tEVSsLFor7tdEz-dCdNQNOyibVTvkMgCYFa_uCBQ50MHpyn8zsMu6HsNx6eo40WNHz55agIwru1wwrzWDlr6sKZHQQF0wMwDGnmfSQQgFvKzn-tBp5F1hX1lGk19QmvWaj_fAiRe_zPWEaJDPzQJUMuMvxg2q25TT-h5lKofjauBuxazUGuXRr40G2JZjbEu8Kfg-ifpszV7o8Pxi53Nvc56HMAjsVeolWyqc9dtCF8jZcufTzvZA_sLp7dq2ZAAqAHO6SIlv0fSQiinNGFyEi18HB7TMap9F42NRBnhScCHwtqMFcUOFa6mRFqpmDpec",
  "expires_in" : 43199,
  "scope" : "read write",
  "sub" : "sub-1",
  "sources" : [ ],
  "roles" : [ "radar-1:ROLE_PARTICIPANT" ],
  "iss" : "ManagementPortal",
  "iat" : 1505835292,
  "jti" : "adb285a4-3b0f-4593-88ef-ad395663007f"
}
```
Now, you can parse the access token out of this response and use it in Authorization header with each request. Note that this token will only grant you privileges to the resources related to the paired subject. Add the following to the header to get access with each request- 
```
Authorization: Bearer <your_access_token>
```
### 2. Get Token by using client credentials
If you have a component that needs to register as a source with a subject but does not have the ability to scan a QR code (like a server side app), then you can also get an access token using the `client credentials grant type`.
These client credentials are registered with the Management Portal using the oauth_client_credentials.csv file. More info on this at [Management Portal](https://github.com/RADAR-CNS/ManagementPortal). When you have these credentials, you can just request a token at by making a POST request as follows - 
```
POST <management_portal_url>/oauth/token
```
With as content type-
```
application/x-www-form-urlencoded
```
And as body-
```
grant_type=client_credentials
```
And HTTP Basic Auth with `username=<your_client_id>` and `password=<your_client_secret>>`

The response will look like - 
```javascript
{
    "access_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJyYWRhcl9yZXN0YXBpIiwiYXVkIjpbInJlc19nYXRld2F5IiwicmVzX01hbmFnZW1lbnRQb3J0YWwiXSwic291cmNlcyI6W10sInNjb3BlIjpbIlNVQkpFQ1QuUkVBRCIsIlBST0pFQ1QuUkVBRCIsIlNPVVJDRS5SRUFEIiwiREVWSUNFVFlQRS5SRUFEIl0sImlzcyI6Ik1hbmFnZW1lbnRQb3J0YWwiLCJleHAiOjE1MTExODMyODksImlhdCI6MTUxMTE4MTQ4OSwianRpIjoiZWNkMTAzOTktZjM5YS00YjVhLTliZDUtYWViMjQ5MzBiMjYwIiwiY2xpZW50X2lkIjoicmFkYXJfcmVzdGFwaSJ9.mf9V8eHRRBrcoquEYpHL-mY7EICg2cWjYxK-_zaPiqFC38FSHFEouPWqP5dLpLyfjdVSxbdXw8JzSuUlpKif346Qmgq_HpI3hdiurqAiomjjrTiY4MWI6ukeGqAXvBFIo4aHjcUCh1EmUwXkGKRG6DDLK63nK98jyhAJxudW-j-eCBhw02QZUC47J53wCKkGamn9YaSMT2EDajM3YxpVV9-HG-klV8rY9zLXwVbX-G-BYBTSqOdyWZdvDJ5UstqOjFqo7lEQVIDK3lxvzwVBshN599X1PYbENX3oiu36AWC85kwxE3LVunDb7SuTPg1zDU0i5HKyCJHPDxhfvVx9S3ItdAf64Ixv2ytA90isHuWpBcYtLA4YUTap58Jgk4vKfUWeaXXiuzxGCdaEd0GohvMKr7a9Wjjlk9i4h2rkRgwt5DWyyxZqefNvUZMrFw81nLIg8xKQeat6Moh4lnBTTRvbwT1Rt4EQlj-ASrhXjqU6yPC7pxunUHW8TKmoKfuwGne3zEGPBHqlA8Cubm7MZQ47G0EnfMY8sl3NOBmDXQmRZfQkmEg0-POnmOurP7y5ZRBeJJmNuye1c1gwQ8hmSBz8s0Nef7dVg-jBvVwQSr4mugKQM7DR9AuFWVO8_VL0XSoeTBmNnGxQCy-WuWeSkq7T-V7Ig6axF4IOdbwD-sE",
    "token_type": "bearer",
    "expires_in": 1799,
    "scope": "SUBJECT.READ PROJECT.READ SOURCE.READ DEVICETYPE.READ",
    "sub": "radar_restapi",
    "sources": [],
    "iss": "ManagementPortal",
    "iat": 1511181489,
    "jti": "ecd10399-f39a-4b5a-9bd5-aeb24930b260"
}
```
You can parse this JSON response to get the access token. Then use this token in the header with each request like - 
```
Authorization: Bearer <your_access_token>
```

This access token will have the access to all the resources listed in the scope parameter. The scope for a client can be changed in the Management Portal configuration.  

**Note that you will need to get a new access token when the current one expires. The expire time is contained within the JSON response.**

## Step 2: Register your device or App as a source to a Subject
For registering your device as a source to a subject, you need to have the `subject ID` of that subject. When you get the access token by scanning the QR code, this id is supplied in the parameter `sub`. For example, in the above example, subject ID would be - 
```
"sub" : "sub-1"
```
For the client_credentials grant type, the subject ID is not supplied with the token, so you will need to know the subject ID of the subject before you can register your device or app.
Once you have the subject ID, You can easily make POST request as follows-
```
POST <management_portal_url>/api/subjects/<your_subject_ID>/sources
```
with Authorization Header as - 
```
Authorization: Bearer <your_access_token>
```
And with Body as - 
```javascript
{

  "sourceTypeCatalogVersion": "<your_version>",
  "sourceTypeModel": "<your_model>",
  "sourceTypeProducer": "<your_model>"
}
```
To get these values, you will need to log into the Management Portal as a System Admin and create a new DeviceType for your device or App and take the values from there. The values should be identical. Meta-data is optional and can include any key and value pairs.

Note that the new Device Type you just created should also be added to the project in which the subject to be paired is enrolled. Also make sure to enable Dynamic source registration when creating a new device. This is shown below - 

![](https://raw.githubusercontent.com/wiki/RADAR-CNS/RADAR-Docker/images/devicetype.png)

* Note that these values have been changed to `Source` instead of `Device` in the above screenshot.
This request above will return a response with information on the created source, e.g.:
```javascript
{
  "id" : 1051,
  "sourceTypeId" : 2,
  "sourceTypeProducer" : "THINC-IT App",
  "sourceTypeModel" : "App",
  "sourceTypeCatalogVersion" : "v1",
  "expectedSourceName" : null,
  "sourceId" : "b1296d84-b26b-47f3-be0b-60ebd3405a66",
  "sourceName" : "App-b1296d84",
  "assigned" : true,
  "attributes" : { }
}
```

The last step is to obtain a new access token that has the source information included since the old token does not contain the new source. This can be done easily by simply following the [Step 1](https://github.com/RADAR-CNS/RADAR-Docker/wiki/Integrate-New-Apps-with-Radar-Platform#step-1-get-the-access-token-from-the-management-portal) again using the refresh token obtained from the previous `access token + refresh token` response.
Now you’re all set to start sending data!

## Step 3: Get the schema version for the Topic
Now that the authorization and source-subject registration is complete, we will need a particular schema (format) in which to send the data from the new App or device. These schemas are registered with the schema registry using the `kafka-radarinit` by taking schema from the github repo [RADAR-Schemas](https://github.com/RADAR-CNS/RADAR-Schemas). So you will have to add the schema and specifications to the github repo or you can add them to the `etc/schema` folder when deploying your RADAR-Docker platform [here](https://github.com/RADAR-CNS/RADAR-Docker/tree/dev/dcompose-stack/radar-cp-hadoop-stack/etc/schema). The schema registry API follows the [Confluent Schema Registry API](https://docs.confluent.io/current/schema-registry/docs/api.html#overview), except it disallows POST and PUT requests.

### 1. Get versions of the schema
After the schemas and topics are registered with the schema registry, you can query the schema registry to get all the versions of a particular schema. For example, if the topic name you want to send the data to is `android_phone_battery_level`, then the key and value schemas for this topic will be `android_phone_battery_level-key` and `android_phone_battery_level-value` respectively. 
Now to get the versions of a particular schema, lets suppose `android_phone_battery_level-key`, you will need to make the following GET request like - 
```
GET <your_schema_registry_url>/subjects/android_phone_battery_level-key/versions
```
The request above will return a response with all the versions in an array like this - 
```json
[1,2,3]
```
You need to take the largest value because this is the latest version of the schema for both the key and value.

### 2. Get the id of the latest version of the schema
Now that you have the latest version, you need to get the unique integer ID of that schema. This is the unique identifier that we will send with each request to Rest Proxy.
To get the schema ID, just make a GET request like - 
```
GET <your_schema_registry_url>/subjects/android_phone_battery_level-key/versions/<your_latest_schema_version>
```
So in our case going with the example above, the request will be made to 
```
GET <your_schema_registry_url>/subjects/android_phone_battery_level-key/versions/3
```
This will return the full information about the schema. A sample response is shown below - 
```json
{
    "subject": "android_phone_battery_level-key",
    "version": 3,
    "id": 5,
    "schema": "{\"type\":\"record\",\"name\":\"ObservationKey\",\"namespace\":\"org.radarcns.kafka\",\"doc\":\"Key of an observation.\",\"fields\":[{\"name\":\"projectId\",\"type\":[\"null\",{\"type\":\"string\",\"avro.java.string\":\"String\"}],\"doc\":\"Project identifier. Null if unknown or the user is not enrolled in a project.\",\"default\":null},{\"name\":\"userId\",\"type\":{\"type\":\"string\",\"avro.java.string\":\"String\"},\"doc\":\"User Identifier created during the enrolment.\"},{\"name\":\"sourceId\",\"type\":{\"type\":\"string\",\"avro.java.string\":\"String\"},\"doc\":\"Unique identifier associated with the source.\"}]}"
}
```
Note that you can also make a GET request to get the latest version like - 
```
GET <your_schema_registry_url>/subjects/android_phone_battery_level-key/versions/latest
```
Here the `"id"` parameter is the unique ID of the schema. Do this for both the key and value schemas. So in our case id of key schema is `5`. This ID will not change very frequently (unless a new version of the schema is released) and thus you do not need to repeat this step very often.

## Step 4: Post data to the Platform
Now that you have the id of the schema for key and value, you need to follow the steps below to send data into kafka via the Rest Proxy. 
### 1. Add the access token to the request header
Add an `Authorization` header with each request when sending the data. This will contain the access token as the Bearer and will look like - 
```
Authorization: Bearer <your_access_token>
```
Note that you will only be able to send the data for the subjects and sources that is contained within the token.
### 2. Create request body
Next step is to add a body to each request that comprises of the Schema Id of key and value and The Data you want to send in `key: value` pairs.
The Structure of the body will look something like -
```javascript
{
  "key_schema_id": <your_key_schema_id>,
  "value_schema_id": <your_value_schema_id>,
  "records": [
     {
        "key": {"a": "b"},
        "value": {"c": "d"}
     }
  ]
}
```
Substitute the schema IDs for key and value you found out in the previous step. Note that the key and value of the record should be in the same format as the schema or else you will get an error code.

### 3. Post the record to kafka
Now that everything is set up, you just need to make a POST request to the Confluent Rest Proxy endpoint. The [Confluent Rest Proxy API](https://docs.confluent.io/current/kafka-rest/docs/api.html#overview) is exposed, but only for Avro data and with additional RADAR Schema content validation. In case of RADAR-Docker (or Radar Platform), the Rest Proxy sits behind a [Gateway](https://github.com/RADAR-CNS/RADAR-Gateway) that passes only authorized requests to Rest Proxy. This is located at the end-point `/kafka`, so we will make a post to a topic at this end-point. 
```
POST <your_radar_platform_url>/kafka/<your_topic_name>
Content-Type: application/vnd.kafka.avro.v2+json
Accept: application/vnd.kafka.v2+json
```
Substitute the topic_name with the desired topic and which corresponds to the schemas in the request body. Thats it, you should now be able to send data into kafka topics. If the POST is successful you will receive a 200 response. If not, then there is probably something wrong with the body or schemas.

## Step 5: Additional enhancements
In addition to the process above, the following enhancements or tweaks may make your app more easy to implement and robust.


### Get the latest schema periodically
Although the schema IDs don't change very often but the schema registry may be updated with a newer version of the same schema which will have a different ID.
It is thus a good practice to retrieve the ID of the latest schema every once in a while (Maybe schedule a daily check).
If you want to get the names of all the schemas in the schema registry, you can make a request like -
```
GET <your_schema_registry_url>/schema/subjects
```
This will produce a response with all the schemas for key and value like -
```
[
    "android_phone_magnetic_field-value",
    "android_phone_acceleration-key",
    "android_phone_relative_location-value",
    "application_record_counts-value",
    "android_pebble_2_heartrate-value",
    "android_phone_light-value",
    "android_empatica_e4_inter_beat_interval-key",
    "android_empatica_e4_inter_beat_interval-value",
    "android_phone_magnetic_field-key",
    "android_pebble_2_battery_level-value",
    "android_phone_light-key",
    "android_phone_usage_event-value",
    "android_biovotion_vsm1_galvanic_skin_response-value",
    "android_pebble_2_heartrate-key",
    "application_external_time-value",
    "android_biovotion_vsm1_energy-value",
    "android_phone_call-key",
    "android_pebble_2_acceleration-key",
    "questionnaire_phq8-value",
    "android_phone_bluetooth_devices-key",
    "android_empatica_e4_acceleration-key",
    "android_phone_gyroscope-value",
    "android_biovotion_vsm1_heartrate_variability-value",
    "android_phone_user_interaction-key",
    "android_phone_user_interaction-value",
    "android_phone_call-value",
    "android_phone_usage_event-key",
    "android_biovotion_vsm1_energy-key",
    "android_biovotion_vsm1_oxygen_saturation-value",
    "android_biovotion_vsm1_heartrate_variability-key",
    "application_uptime-value",
    "android_biovotion_vsm1_ppg_raw-value",
    "android_phone_gyroscope-key",
    "application_server_status-value",
    "android_pebble_2_heartrate_filtered-value",
    "android_biovotion_vsm1_acceleration-key",
    "android_empatica_e4_electrodermal_activity-value",
    "android_biovotion_vsm1_temperature-value",
    "android_empatica_e4_acceleration-value",
    "application_external_time-key",
    "android_phone_step_count-key",
    "android_phone_relative_location-key",
    "android_biovotion_vsm1_temperature-key",
    "android_biovotion_vsm1_led_current-key",
    "android_phone_battery_level-key",
    "android_phone_step_count-value",
    "questionnaire_phq8-key",
    "android_phone_sms_unread-value",
    "thincit_trails-value",
    "android_biovotion_vsm1_acceleration-value",
    "android_pebble_2_heartrate_filtered-key",
    "android_biovotion_vsm1_galvanic_skin_response-key",
    "android_pebble_2_acceleration-value",
    "thincit_symbol_check-value",
    "android_phone_contacts-value",
    "application_server_status-key",
    "android_biovotion_vsm1_battery_level-key",
    "thincit_symbol_check-key",
    "thincit_spotter-key",
    "android_biovotion_vsm1_oxygen_saturation-key",
    "android_empatica_e4_electrodermal_activity-key",
    "android_phone_bluetooth_devices-value",
    "thincit_code_breaker-key",
    "android_phone_sms_unread-key",
    "application_record_counts-key",
    "thincit_code_breaker-value",
    "android_phone_sms-key",
    "android_phone_acceleration-value",
    "android_phone_battery_level-value",
    "android_biovotion_vsm1_ppg_raw-key",
    "android_empatica_e4_blood_volume_pulse-value",
    "application_uptime-key",
    "thincit_spotter-value",
    "android_phone_sms-value",
    "android_biovotion_vsm1_led_current-value",
    "android_empatica_e4_blood_volume_pulse-key",
    "android_empatica_e4_temperature-key",
    "thincit_trails-key",
    "android_biovotion_vsm1_respiration_rate-key",
    "android_empatica_e4_battery_level-value",
    "android_empatica_e4_temperature-value",
    "android_biovotion_vsm1_blood_volume_pulse-value",
    "android_pebble_2_battery_level-key",
    "android_biovotion_vsm1_respiration_rate-value",
    "android_phone_contacts-key",
    "android_biovotion_vsm1_battery_level-value",
    "android_empatica_e4_battery_level-key",
    "android_biovotion_vsm1_heartrate-key",
    "android_biovotion_vsm1_blood_volume_pulse-key",
    "android_biovotion_vsm1_heartrate-value"
]
```

### Refresh the token before it expires
The Access token obtained in [Step 1]() will expire in sometime, specified by the parameter `"expires_in"` that is contained in the JSON response along with the token. You should take care to get a new Access token whenever the current one expires using the current refresh_token. Otherwise the old token will expire and the app will not be able send data to kafka. For easy implementation of this, the java libraries are described in the next part.


### Use OAuth client libraries if implementing in Java
If you are using the client_credentials grant type then you can use Java library `oauth-client-util` which is available at bintray. For use in gradle, add this - 
```groovy
...
repositories {
    mavenCentral()
    maven { url 'https://dl.bintray.com/radar-cns/org.radarcns' }
}
dependencies {
...
    compile group: 'org.radarcns', name: 'oauth-client-util', version: 0.2.1
...
}
...
```
To see how how to use it see its implementation in source code of [Redcap Integration App](https://github.com/RADAR-CNS/RADAR-RedcapIntegration).

If you are using the refresh token grant type, then the libraries for QR code and OAuth2 available at [QR code library](https://github.com/RADAR-CNS/radar-commons-android/tree/master/radar-android-login-qr) and [OAuth2 library](https://github.com/RADAR-CNS/radar-commons-android/tree/master/radar-android-login-oauth2) maybe useful. To include these, add the following your build.gradle file - 
```groovy
...
repositories {
    jcenter()
    maven { url  'http://dl.bintray.com/radar-cns/org.radarcns' }
    ...
}

dependencies {
    ...
    compile 'org.radarcns:radar-android-login-oauth2:0.3'
    compile 'org.radarcns:radar-android-login-qr:0.3'
    ...
}
...
```
On information about implementation, take a look at the source code of [radar-prmt-android app](https://github.com/RADAR-CNS/radar-prmt-android)