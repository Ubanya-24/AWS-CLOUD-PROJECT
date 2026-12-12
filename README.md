# AWS Static Website Hosting – Portfolio Website

A responsive personal portfolio website built with HTML, CSS and JavaScript, hosted as a static website on **Amazon S3**.

🔗 **Live Demo:** `http://<your-bucket-name>.s3-website-<region>.amazonaws.com`

## Overview

This project shows how to host a static website on AWS without managing any servers. The site is a single-page portfolio with About, Skills, Projects and Contact sections, deployed using the S3 static website hosting feature.

## Features

- Responsive layout that works on desktop and mobile
- Mobile navigation menu with toggle (JavaScript)
- Smooth section-based navigation
- Auto-updating footer year
- Fallback fonts, so it works without an external font connection
- No frameworks or build tools, just plain HTML, CSS and JS

## Tech Stack

| Area | Technology |
|------|------------|
| Frontend | HTML5, CSS3, JavaScript |
| Hosting | Amazon S3 (Static Website Hosting) |
| Version Control | Git, GitHub |

## Project Structure

```text
aws-static-website-hosting/
├── index.html    # Page structure and content
├── styles.css    # Styling and responsive layout
├── script.js     # Mobile menu toggle and footer year
└── README.md
```

## Run Locally

1. Clone the repository
   ```bash
   git clone https://github.com/Ubanya-24/AWS-CLOUD-PROJECT.git
   ```
2. Open the folder and double-click `index.html` in your browser.

## Deploy on AWS S3

1. Sign in to the AWS Management Console and open **Amazon S3**.
2. Create a bucket with a globally unique name.
3. Go to **Properties → Static website hosting**, enable it and set the index document to `index.html`.
4. Upload `index.html`, `styles.css` and `script.js` to the bucket root.
5. Turn off "Block public access" for the bucket and add a bucket policy that allows **read-only** (`s3:GetObject`) access to the objects.
6. Open the **website endpoint** from the Static website hosting section and test the site.

> **Note:** The S3 website endpoint serves content over HTTP only. For HTTPS, put Amazon CloudFront in front of the bucket (not part of this project).

## Screenshots

<!-- Add your own screenshots to a "screenshots" folder and link them here -->
<!-- ![Website](screenshots/website.png) -->
<!-- ![S3 Bucket](screenshots/s3-bucket.png) -->
<!-- ![Static Hosting Config](screenshots/static-hosting.png) -->

## What I Learned

- How S3 static website hosting works
- Configuring bucket policies and public read access
- Basics of deploying a website to the cloud
- Using Git and GitHub to manage a project

## Future Improvements

- Add CloudFront for HTTPS and faster delivery
- Use a custom domain with Route 53
- Automate deployment with GitHub Actions

## Author

**Ubanya A**
[GitHub](https://github.com/Ubanya-24) · [LinkedIn](https://www.linkedin.com/in/ubanya-anbarasu)
