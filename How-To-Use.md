
---

1. <a href="#Requisites">Requisites</a>
1. <a href="#Github section">Github steps</a>
1. <a href="#AWS section">AWS steps</a>
1. <a href="#Deploy app">Deploy app</a>
1. <a href="#Post deploy">Post deploy</a>
1. <a href="#Operation">Operation</a>
1. <a href="#Delete resources">Delete resources</a>

---

<a name="Requisites" />

The "Jepetobot" application does not require any type of installation for its implementation.

As the entire infrastructure is automated in the cloud, <ins>it is not necessary to install anything locally</ins>. You only need to have the following:

<div style="border: 2px solid black;">
<img src="https://raw.githubusercontent.com/Alexvidalcor/jepetobot/master/src/images/Readme-started1.png" height="100" width="200" />
</div>

* The Github account is necessary to fork the code and to be able to execute the [deployment automations](https://github.com/Alexvidalcor/jepetobot/tree/master/.github/workflows)

* To create an account on Github, go to the [official website](https://github.com/) and follow the steps described there.

<div style="border: 2px solid black;">
<img src="https://raw.githubusercontent.com/Alexvidalcor/jepetobot/master/src/images/Readme-started2.png" height="100" width="200"/>
</div>

* Obviously, you need a Telegram account to deploy a bot on Telegram.

* To create a Telegram account, you must download a Telegram client and follow the steps described there.

* It is necessary to obtain a token from the Telegram Bot API.

* Instructions for it are [HERE](https://core.telegram.org/bots#how-do-i-create-a-bot).
  
<div style="border: 2px solid black;">
<br><img src="https://raw.githubusercontent.com/Alexvidalcor/jepetobot/master/src/images/Readme-started3.png" height="80" width="200"/><br><br>
</div>

* All the infrastructure of the application is deployed in AWS, therefore, an account is needed in said public cloud provider to be able to create the necessary resources.

* You can see how to create an AWS account [HERE](https://docs.aws.amazon.com/accounts/latest/reference/manage-acct-creating.html)

* It is necessary to obtain a Access Key and a Secret Access Key from the AWS Management Console.

* Instructions for it are [HERE](https://repost.aws/knowledge-center/create-access-key)

<div style="border: 2px solid black;">
<br><img src="https://raw.githubusercontent.com/Alexvidalcor/jepetobot/master/src/images/Readme-started4.png" height="60" width="200"/><br><br>
</div>

* The main functionality of Jepetobot is based on the OpenAi api, therefore an account is needed there.

* To create an OpenAi account, you can click [HERE](https://auth0.openai.com/u/signup/)

* It is necessary to obtain a token from the OpenAI API.

* Instructions for it are [HERE](https://platform.openai.com/docs/introduction/tokens).


| :exclamation:  Although not recommended, this guide assumes that the AWS keys to be used are root user to avoid further complexity. If you are an advanced AWS user, you can use a user with more appropriate custom permissions for this task.  |
|-----------------------------------------|


| :zap:        All use of cloud and OpenAi api generate costs, use it at your own risk!   |
|-----------------------------------------|

---

<a name="Github section" />

## Github steps

First of all, once you are logged into Github, you must go to the [jepetobot repository](https://github.com/Alexvidalcor/jepetobot/) and click on the fork button as indicated in the following image:

<div style="border: 2px solid black;">
<br><img src="https://raw.githubusercontent.com/Alexvidalcor/jepetobot/master/src/images/Wiki-image1.png" height="70" width="500"/><br><br>
</div>

At that point, you will have a copy of the project in your Github account that you can customize.

Once the Jepetobot project is located in your Github account, you must enter in settings:

<div style="border: 2px solid black;">
<br><img src="https://raw.githubusercontent.com/Alexvidalcor/jepetobot/master/src/images/Wiki-image2.png" height="140" width="300"/><br><br>
</div>

Next, you must go to "secrets and variables" and click on "Actions":

<div style="border: 2px solid black;">
<br><img src="https://raw.githubusercontent.com/Alexvidalcor/jepetobot/master/src/images/Wiki-image3.png" height="140" width="300"/><br><br>
</div>

Once there, you must click on "New repository secret" and add the following secrets:

* **AWS_ACCESS_KEY_ID**: It's a set of credentials that allow you to programmatically access AWS services and resources. Instructions for get it are [HERE](https://platform.openai.com/docs/introduction/tokens).

* **AWS_ACCOUNT**: It's a unique identifier assigned to an Amazon Web Services (AWS) account. It is a 12-digit number that is used to identify and authenticate the AWS account when accessing AWS services and resources.

* **AWS_BUCKET_NAME**: Name of the bucket where the jepetobot versions will be stored. This value is only useful for developers who want to experiment with jepeto and automatically update their code. (eg. NONE)

* **AWS_KEY (optional)**: Name of the ssh key linked to the ec2 instance that is automatically created. It can be any name (eg NONE)

* **AWS_REGION**: AWS Region where the resources will be deployed. This section is important because not all regions have the same services or prices (eg eu-west-1)

* **AWS_SECRET_ACCESS_KEY**: It's a long, secret string of characters that is used to authenticate and authorize access to AWS services and resources. Together with an access key ID, the secret key is used to sign requests made to AWS services, ensuring that only authorized users and applications can access the resources.

* **AWS_SG (optional)**: If you want to use an existing aws Security group (A a type of virtual firewall that allows you to control network traffic entering and leaving your cloud resources), you must specify it here. By default an automatic Security group is created if you put "NONE" here. (eg. NONE)

* **AWS_SG_PORTS (optional)**: If you specify the value "NONE" in AWS_SG, a Security Group will be created by default. So, the open ports for that Security Group will be set here (eg [80,443], brackets included)

* **AWS_TAG_NAME**: It's a label or metadata key-value pair that can be applied to AWS resources (eg jepeto)

* **AWS_VPC_ID**: By default when creating the AWS account, AWS creates a default vpc per region, whose id can be used to insert here. Any valid vpc id can be used. Automatic VPC creation is not done yet.

Finally it should be something like this:

<div style="border: 2px solid black;">
<br><img src="https://raw.githubusercontent.com/Alexvidalcor/jepetobot/master/src/images/Wiki-image4.png" height="500" width="200"/><br><br>
</div>

The next step within Github is to execute the "action" that will deploy all the infrastructure in the AWS cloud. Therefore, within the Github repository, you must click on "Actions":

<div style="border: 2px solid black;">
<br><img src="https://raw.githubusercontent.com/Alexvidalcor/jepetobot/master/src/images/Wiki-image5.png" height="60" width="700"/><br><br>
</div>

And then in "Deploy Resources":

<div style="border: 2px solid black;">
<br><img src="https://raw.githubusercontent.com/Alexvidalcor/jepetobot/master/src/images/Wiki-image6.png" height="300" width="260"/><br><br>
</div>

Finally, by clicking on "Run Workflow", the Jepetobot resources will be automatically deployed in the cloud:

<div style="border: 2px solid black;">
<br><img src="https://raw.githubusercontent.com/Alexvidalcor/jepetobot/master/src/images/Wiki-image7.png" height="300" width="300"/><br><br>
</div>

Thus, when clicking again on "Actions", it will be seen how a new execution has been generated:

<div style="border: 2px solid black;">
<br><img src="https://raw.githubusercontent.com/Alexvidalcor/jepetobot/master/src/images/Wiki-image8.png" height="260" width="1000"/><br><br>
</div>

Running | Success
--- | --- |
 | <img src="https://raw.githubusercontent.com/Alexvidalcor/jepetobot/master/src/images/Wiki-image9.png" height="260" width="500"/> | <img src="https://raw.githubusercontent.com/Alexvidalcor/jepetobot/master/src/images/Wiki-image10.png" height="400" width="330"/> | 


When the execution has completed successfully, we can verify that the resources have been deployed correctly. In this way, you have to enter AWS and access the Cloudformation service:

<div style="border: 2px solid black;">
<br><img src="https://raw.githubusercontent.com/Alexvidalcor/jepetobot/master/src/images/Wiki-image11.png" height="230" width="1000"/><br><br>
</div>

Click on "Stacks":

<div style="border: 2px solid black;">
<br><img src="https://raw.githubusercontent.com/Alexvidalcor/jepetobot/master/src/images/Wiki-image12.png" height="260" width="200"/><br><br>
</div>

And you should see something similar to the following:

<div style="border: 2px solid black;">
<br><img src="https://raw.githubusercontent.com/Alexvidalcor/jepetobot/master/src/images/Wiki-image13.png" height="330" width="500"/><br><br>
</div>

As an additional check, we will verify that the S3 bucket has been created correctly. Therefore, it will go to the S3 service in AWS:

<div style="border: 2px solid black;">
<br><img src="https://raw.githubusercontent.com/Alexvidalcor/jepetobot/master/src/images/Wiki-image14.png" height="240" width="1000"/><br><br>
</div>

And you should see a bucket with the name similar to the following:

<div style="border: 2px solid black;">
<br><img src="https://raw.githubusercontent.com/Alexvidalcor/jepetobot/master/src/images/Wiki-image15.png" height="100" width="350"/><br><br>
</div>

As the last step in the Github setup, you should copy the name of the s3 bucket that you have in your AWS account and region, go back to the "Action Secrets" that were introduced at the beginning of the guide and insert the bucket name in "AWS_BUCKET_NAME":

<div style="border: 2px solid black;">
<br><img src="https://raw.githubusercontent.com/Alexvidalcor/jepetobot/master/src/images/Wiki-image16.png" height="80" width="400"/><br><br>
</div>

With the s3 bucket name correctly set, Jepetobot can be deployed on the infrastructure that is already set up in the cloud and you can continue to the next AWS section.

---

<a name="AWS section" />

## AWS steps

From this point on, as already mentioned in the requirements, both Telegram and OpenAi tokens must be established in AWS so that Jepetobot can function properly.

Therefore, you must go to the "Secret Manager" service within AWS and find something similar to this:

<div style="border: 2px solid black;">
<br><img src="https://raw.githubusercontent.com/Alexvidalcor/jepetobot/master/src/images/Wiki-image21.png" height="270" width="250"/><br><br>
</div>

Click there and locate "Retrieve Secret Value":

<div style="border: 2px solid black;">
<br><img src="https://raw.githubusercontent.com/Alexvidalcor/jepetobot/master/src/images/Wiki-image22.png" height="80" width="900"/><br><br>
</div>

Next, you must insert the tokens as shown in the following image and click on "save":

<div style="border: 2px solid black;">
<br><img src="https://raw.githubusercontent.com/Alexvidalcor/jepetobot/master/src/images/Wiki-image23.png" height="260" width="900"/><br><br>
</div>

 | :zap:        The "idUsersAllowed" section can be created as in the image at the moment, as a test.  |
|-----------------------------------------|

---

<a name="Deploy app" />

## Deploy app

Time to fully deploy Jepetobot. You have to go to the "Actions" section in your Jepetobot repository on Github, and locate "Deploy application":

<div style="border: 2px solid black;">
<br><img src="https://raw.githubusercontent.com/Alexvidalcor/jepetobot/master/src/images/Wiki-image17.png" height="270" width="250"/><br><br>
</div>

And click on "Run workflow" twice, the same as you did on previous steps:

<div style="border: 2px solid black;">
<br><img src="https://raw.githubusercontent.com/Alexvidalcor/jepetobot/master/src/images/Wiki-image18.png" height="280" width="500"/><br><br>
</div>

From that moment, Jepetobot will be deployed successfully:


Running | Success
--- | --- |
 | <img src="https://raw.githubusercontent.com/Alexvidalcor/jepetobot/master/src/images/Wiki-image19.png" height="100" width="400"/> | <img src="https://raw.githubusercontent.com/Alexvidalcor/jepetobot/master/src/images/Wiki-image20.png" height="350" width="800"/> | 


| :zap:        The deployment usually takes about 5 minutes to complete, if the execution of the "action" has been correct, everything should be fine. Thus, the "action" receives confirmation from AWS codedeploy to finish successfully.   |

|-----------------------------------------|

---

<a name="Post deploy" />

## Post deploy

To start Jepetobot in Telegram, you must find it in the Telegram search button by the name you assigned it when creating the Telegram token.

Once located, when trying to talk to him, Jepetobot's response will be that it does not have permissions to respond to the user, and then it will display a number.

That number is the telegram user id of the person Jepetobot is replying to and will need to be entered in "idUsersAllowed" as shown in the AWS secret manager steps above.

 | :zap:        The reason for having this very restrictive policy by default is to keep OpenAI API costs under control.   |
|-----------------------------------------|


Additionally, to confirm the correct operation of Jepetobot, you can go to the AWS cloudwatch service and search the "log group" section:

<div style="border: 2px solid black;">
<br><img src="https://raw.githubusercontent.com/Alexvidalcor/jepetobot/master/src/images/Wiki-image25.png" height="400" width="330"/><br><br>
</div>

There should be a group called "Jepetobot-log_group", and within said group, three log streams should be located as in the image:

<div style="border: 2px solid black;">
<br><img src="https://raw.githubusercontent.com/Alexvidalcor/jepetobot/master/src/images/Wiki-image26.png" height="300" width="400"/><br><br>
</div>

Each log stream saves a series of records that monitor the application. This example can be seen in the following image:

<div style="border: 2px solid black;">
<br><img src="https://raw.githubusercontent.com/Alexvidalcor/jepetobot/master/src/images/Wiki-image27.png" height="340" width="1000"/><br><br>
</div>

---

<a name="Operation" />

### Operation

Adapted to the latest chatgpt model | 'Identity' change from bot options | 'Temperature' change from bot options
--- | --- | --- |
 | <img src="https://raw.githubusercontent.com/Alexvidalcor/jepetobot/master/src/images/Readme-image1.gif" height="400" width="200"/> | <img src="https://raw.githubusercontent.com/Alexvidalcor/jepetobot/master/src/images/Readme-image2.gif" height="400" width="200"/> | <img src="https://raw.githubusercontent.com/Alexvidalcor/jepetobot/master/src/images/Readme-image3.gif" height="400" width="200"/> |

---

<a name="Delete resources" />

## Delete Jepetobot

If, once Jepetobot has been deployed on AWS, you want to remove it from your AWS account for any reason, it is as simple as going to the AWS cloudformation service and deleting all the stacks associated with jepetobot:

<div style="border: 2px solid black;">
<br><img src="https://raw.githubusercontent.com/Alexvidalcor/jepetobot/master/src/images/Wiki-image24.png" height="400" width="900"/><br><br>
</div>



