roomRequest is a bot that runs on nodejs. While this code can be run in your own environment, the quickest way to test it out, is leveraging the deploy to Heroku button. This will install all the require node packages and setup a free-tier mongoDB on mLab. 

roomRequest interfaces with three other systems. Before deploying roomRequest, the following items need to be completed.

## Spark Bot
Obtain a Spark bot token. If you do not know how to do this, follow these [instructions](https://developer.ciscospark.com/bots.html). Save the bot token that was generated, we will it soon.

## api.ai
api.ai is used to capture input from the user. api.ai allows the order of this information to vary. For example the end user can type: "ORD tomorrow at 1pm" or "book ORD". The first example provided the bot with all the info it needs to lookup an available space. In the second example the date and time were not provided. The bot will continue ask for the missing information.

1. [Log In](https://api.ai) to API.AI
1.  Click on "Create Agent" 

    ![step 1](https://s3.amazonaws.com/bdm-files/bots/roomRequest/github/apiai_step1.png)
1. Fill in the name, description, and default time zone. Click "Save".

    ![step 2](https://s3.amazonaws.com/bdm-files/bots/roomRequest/github/apiai_step2.png) 
1. Once complete, you will be returned to the api.ai console. Click the gear next to the newly created agent.

    ![step 3](https://s3.amazonaws.com/bdm-files/bots/roomRequest/github/apiai_step3.png)
1. Copy the Client access token. This will be needed later when we deploy configure roomRequest.

    ![step 4](https://s3.amazonaws.com/bdm-files/bots/roomRequest/github/apiai_step4.png)
1. Click on "Export and Import" and then "Import From ZIP". Upload the roomRequestAPIai.zip file found in this repo's sample folder. This will create the api.ai intents and entities.

    ![step 5](https://s3.amazonaws.com/bdm-files/bots/roomRequest/github/apiai_step5.png)   
1. Once imported you should see the following:

    ![step 6](https://s3.amazonaws.com/bdm-files/bots/roomRequest/github/apiai_step6.png)

    ![step 7](https://s3.amazonaws.com/bdm-files/bots/roomRequest/github/apiai_step7.png)
1. The location entity is used to determine what building IDs exist. "ORD" was added and matches the example database information. This will need to be updated to include information relevant to your deployment. The other entities aren't used yet. They are items I plan on adding in the future.

    ![step 8](https://s3.amazonaws.com/bdm-files/bots/roomRequest/github/apiai_step8.png)     

## EWS Requirements
In order for roomRequest to pull free/busy information and book rooms, a service account needs to be created and given application impersonation rights. Below is an example of how to set this up on Office 365. Start by creating an account to use for scheduling. Once that is done follow these steps.
1. Log In to: [https://outlook.office365.com/ecp/](https://outlook.office365.com/ecp/) with your admin credentials.

1. Click on "Permissions" and make sure "admin roles" is selected.

1. Click on the plus sign to create a new Role group.

1. On the New Role group pop up window, type in a name for the role.

1. Click the plus sign below the Roles: area and select ApplicationImpersonation in the list under DISPLAY NAME then click the "add" button and then click "OK"

![step 6](https://s3.amazonaws.com/bdm-files/bots/roomRequest/github/ews_step6.png)
1. Under the Members: section click on the plus sign and select the user that you created previously as a service account to use with roomRequest. Next click "add" and then click "ok".

![step 7](https://s3.amazonaws.com/bdm-files/bots/roomRequest/github/ews_step7.png)
1. You have successfully created your service account and added the **ApplicationImpersonation** role.

## Deploy to Heroku
If you have never used Heroku before, create a free account [https://www.heroku.com](Here). Because this deployment uses the mLab mongoDB add-on, you will need to have a credit card on file. Since we are using the mLab sandbox, you will not be charged. 

You are now ready to deploy to Heroku! Click the button below to get started.

[![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy?template=https://github.com/bdm1981/roomRequest-Spark-Bot)
  