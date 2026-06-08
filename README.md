# Host a Static Website on AWS Using S3 and Amplify

A step-by-step guide to deploying a static website on Amazon Web Services (AWS) using Amazon S3 and AWS Amplify Hosting.

This approach is ideal for hosting static websites built with HTML, CSS, JavaScript, and image assets without managing servers or infrastructure.

![Project Architecture](./images/s3-amplify-deployment-architecture.png)

## Prerequisites

Before getting started, make sure you have:

- An active AWS account
- A static website project (HTML, CSS, JavaScript, images, etc.)
- Permission to create AWS resources

## Project Structure

For this tutorial, the project contains:

```bash
project/
├── index.html
├── css/
│ └── style.css
├── images/
│ └── ...
└── README.md
```

> You can use any static website structure as long as it contains the required frontend assets.

## Step 1: Create Your Static Website

Prepare your static website files and folders.

Example:

- HTML files
- CSS files
- JavaScript files
- Images and other static assets

> This repository contains a simple example of a static website that can be deployed using this method.

## Step 2: Sign In to AWS

Log in to your AWS Management Console.

```text
https://console.aws.amazon.com
```

## Step 3: Create an Amazon S3 Bucket

Navigate to the **Amazon S3** service and create a new bucket.

### 3.1 Create a General Purpose Bucket

![Create A Bucket](./images/s3-create-bucket.png)

### 3.2 Provide a Unique Bucket Name

Choose a globally unique bucket name.

![Bucket Name](./images/s3-bucket-name.png)

Once completed, AWS will create the bucket for you.

### 3.3 Upload Website Files

Open the newly created bucket and upload all website files and folders.

![Upload Files](./images/s3-upload-1.png)

![Upload Files](./images/s3-upload-2.png)

> **Note:** You can either drag and drop files directly into the S3 bucket or upload them manually.

### 3.4 Create an Amplify App from S3

After uploading the files:

1. Open the **Properties** tab of the bucket
2. Scroll to the bottom of the page
3. Locate the **Create Amplify App** option
4. Click the button to connect your S3-hosted content with AWS Amplify

![S3 Properties](./images/s3-properties.png)

![Create Amplify App](./images/s3-create-amplify-app.png)

## Step 4: Deploy Using AWS Amplify

Once the S3 bucket is connected, AWS Amplify will automatically initialize the hosting configuration.

![Amplify Initialization](./images/amplify-init.png)

Click **Save and Deploy** to start the deployment process.

![Amplify Deployment](./images/amplify-deploy.png)

AWS Amplify will:

- Configure hosting
- Deploy your static assets
- Generate a public URL for your website

The deployment process may take a few moment to complete.

## Access Your Live Website

After a successful deployment, AWS Amplify will provide a hosted URL.

You can use this URL to:

- Access your website
- Share it publicly
- Test your deployment

## Benefits of Using S3 + Amplify

- Simple deployment process
- Fully managed hosting
- Automatic HTTPS support
- Global content delivery
- Scalable infrastructure
- No server management required

## Services Used

| Service     | Purpose                     |
| ----------- | --------------------------- |
| Amazon S3   | Store static website files  |
| AWS Amplify | Deploy and host the website |

## Conclusion

Using **Amazon S3** and **AWS Amplify**, you can quickly deploy and host static websites with minimal configuration. Simply upload your project files to an S3 bucket, connect the bucket to Amplify, and deploy your application in just a few clicks.

This approach is perfect for personal portfolios, landing pages, documentation sites, and other static web applications.
