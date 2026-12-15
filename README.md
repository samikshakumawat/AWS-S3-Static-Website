# AWS S3 Static Website Hosting

## Project Overview
This project demonstrates how to host a static website using Amazon Simple Storage Service (Amazon S3). The website files are stored in an S3 bucket and delivered to visitors through the S3 static website endpoint.

## Technologies Used
- Amazon Web Services (AWS)
- Amazon S3
- HTML
- AWS Bucket Policy

## AWS Services Implemented
1. **Amazon S3:** Stores the website files.
2. **Static Website Hosting:** Serves the website through an endpoint.
3. **Bucket Policy:** Grants public read-only access to website objects.

## Architecture

Browser → S3 Website Endpoint → index.html

## Implementation Steps
1. Created an S3 bucket in the Mumbai region.
2. Uploaded the `index.html` file.
3. Enabled static website hosting.
4. Configured Block Public Access settings.
5. Added a bucket policy allowing public read access.
6. Accessed the deployed website using the S3 website endpoint.

## Live Website
[Visit My Website](http://sam-cloud-website-2026.s3-website.ap-south-1.amazonaws.com)

## Repository Contents
- `index.html` – Main webpage.
- `README.md` – Project documentation.

## Learning Outcomes
- Learned Amazon S3 object storage.
- Understood static website hosting.
- Configured AWS bucket permissions and policies.
- Successfully deployed a website using AWS.
