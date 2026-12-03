<div align="center">

# ☁️ AWS Static Website Hosting

**Hosting a static website on Amazon S3 with public access and a bucket policy**

![AWS](https://img.shields.io/badge/AWS-S3-orange?logo=amazons3&logoColor=white)
![Region](https://img.shields.io/badge/Region-ap--south--1%20(Mumbai)-blue)
![HTML5](https://img.shields.io/badge/HTML5-Static%20Site-E34F26?logo=html5&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

</div>

---

## 👤 Intern Details

| Field | Details |
|-------|---------|
| **Intern ID** | CIS258 |
| **Full Name** | Shubham Akbari |
| **No. of Weeks** | 1 |
| **Project Name** | AWS Static Website Hosting |
| **Project Scope** | Host a static HTML website on Amazon S3 in the Asia Pacific (Mumbai) region, enable S3 static website hosting, and make the site publicly readable using a bucket policy. |
| **Internship** | Cloud Computing Internship, CodTech IT Solutions |

---

## 📌 Table of Contents
1. [Project Overview](#-project-overview)
2. [Objectives](#-objectives)
3. [Architecture](#-architecture)
4. [Technologies Used](#-technologies-used)
5. [Project Structure](#-project-structure)
6. [Source Code](#-source-code)
7. [Step-by-Step Implementation](#-step-by-step-implementation)
8. [Screenshots](#-screenshots)
9. [Testing and Verification](#-testing-and-verification)
10. [Troubleshooting](#-troubleshooting)
11. [Security Considerations](#-security-considerations)
12. [Cleanup](#-cleanup)
13. [Key Learnings](#-key-learnings)
14. [Conclusion](#-conclusion)

---

## 📖 Project Overview
This project demonstrates how to host a **static website** on **Amazon S3** without managing any server. The site consists of an `index.html` home page and an `error.html` page. S3 static website hosting is enabled on the bucket, and a **bucket policy** grants public read access so anyone on the internet can open the site through the S3 website endpoint.

## 🎯 Objectives
- Create an S3 bucket in the `ap-south-1` (Mumbai) region.
- Upload website files to the bucket.
- Enable static website hosting with an index and error document.
- Allow public read access using a bucket policy.
- Verify the website is live in a browser.

## 🏗️ Architecture

```
   User (Browser)
        │  HTTP request
        ▼
 S3 Website Endpoint
 http://mari-website-2026.s3-website.ap-south-1.amazonaws.com
        │
        ▼
 S3 Bucket: mari-website-2026
   ├── index.html   (home page)
   └── error.html   (404 page)
        ▲
        │ allowed by
 Bucket Policy (public s3:GetObject)
```

## 🛠️ Technologies Used
- **Amazon S3** (storage and static website hosting)
- **AWS Management Console**
- **HTML5 and CSS3**
- **JSON** (bucket policy)

## 📂 Project Structure

```
aws-static-website-hosting/
├── README.md
├── source-code/
│   ├── index.html
│   └── error.html
├── screenshots/
│   ├── 01-bucket-created.png
│   ├── 02-block-public-access-off.png
│   ├── 03-files-uploaded.png
│   ├── 04-edit-static-website-hosting.png
│   ├── 05-static-website-hosting-enabled.png
│   ├── 06-bucket-policy.png
│   └── 07-live-website.png
└── documentation/
    └── bucket-policy.json
```

## 💻 Source Code

### `source-code/index.html`
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>My AWS Static Website</title>
  <style>
    :root {
      --bg: #f6f8fb;
      --surface: #ffffff;
      --text: #14213d;
      --muted: #5a6478;
      --accent: #1a6dd9;
      --border: #dde3ec;
    }
    @media (prefers-color-scheme: dark) {
      :root {
        --bg: #0f1624;
        --surface: #182236;
        --text: #eef2f9;
        --muted: #9aa6bd;
        --accent: #6aa8ff;
        --border: #2a3652;
      }
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.6;
    }
    header, main, footer {
      max-width: 760px;
      margin: 0 auto;
      padding: 0 20px;
    }
    header { padding-top: 64px; padding-bottom: 32px; }
    h1 { font-size: clamp(2rem, 6vw, 3rem); line-height: 1.15; margin-bottom: 12px; }
    header p { color: var(--muted); font-size: 1.1rem; max-width: 60ch; }
    section {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 24px;
      margin-bottom: 20px;
    }
    h2 { font-size: 1.25rem; margin-bottom: 10px; }
    ul { padding-left: 20px; color: var(--muted); }
    li { margin-bottom: 6px; }
    a { color: var(--accent); }
    a:focus-visible { outline: 2px solid var(--accent); outline-offset: 2px; }
    footer { padding-top: 16px; padding-bottom: 48px; color: var(--muted); font-size: 0.9rem; }
  </style>
</head>
<body>
  <header>
    <h1>Hello from AWS S3 and CloudFront</h1>
    <p>This website is hosted as a static site on Amazon S3 and delivered over HTTPS using Amazon CloudFront.</p>
  </header>

  <main>
    <section>
      <h2>About this project</h2>
      <p style="color: var(--muted);">
        I built this project to learn how static web hosting works on AWS. The files are stored in an S3 bucket,
        and CloudFront serves them quickly from edge locations around the world.
      </p>
    </section>

    <section>
      <h2>Services used</h2>
      <ul>
        <li>Amazon S3: stores the website files</li>
        <li>Amazon CloudFront: HTTPS and fast content delivery</li>
        <li>Origin Access Control: keeps the bucket private</li>
        <li>Route 53 and ACM (optional): custom domain and SSL certificate</li>
      </ul>
    </section>

    <section>
      <h2>Try the error page</h2>
      <p style="color: var(--muted);">
        Open a page that does not exist, for example
        <a href="/page-that-does-not-exist.html">/page-that-does-not-exist.html</a>,
        to see the custom error page.
      </p>
    </section>
  </main>

  <footer>
    <p>&copy; 2026 My AWS Project. Hosted on AWS.</p>
  </footer>
</body>
</html>
```

### `source-code/error.html`
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Page not found</title>
  <style>
    :root {
      --bg: #f6f8fb;
      --text: #14213d;
      --muted: #5a6478;
      --accent: #1a6dd9;
      --accent-text: #ffffff;
    }
    @media (prefers-color-scheme: dark) {
      :root {
        --bg: #0f1624;
        --text: #eef2f9;
        --muted: #9aa6bd;
        --accent: #6aa8ff;
        --accent-text: #0f1624;
      }
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 24px;
      font-family: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
      background: var(--bg);
      color: var(--text);
      text-align: center;
    }
    .code { font-size: clamp(4rem, 18vw, 8rem); font-weight: 700; line-height: 1; color: var(--accent); }
    h1 { font-size: 1.6rem; margin: 12px 0 8px; }
    p { color: var(--muted); max-width: 44ch; margin: 0 auto 24px; }
    a.button {
      display: inline-block;
      padding: 10px 22px;
      border-radius: 8px;
      background: var(--accent);
      color: var(--accent-text);
      text-decoration: none;
      font-weight: 600;
    }
    a.button:focus-visible { outline: 2px solid var(--text); outline-offset: 3px; }
  </style>
</head>
<body>
  <main>
    <div class="code">404</div>
    <h1>This page does not exist</h1>
    <p>The page you tried to open was not found. It may have been moved or the link may be wrong.</p>
    <a class="button" href="/index.html">Go to the home page</a>
  </main>
</body>
</html>
```

### `documentation/bucket-policy.json`
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::mari-website-2026/*"
    }
  ]
}
```

---

## 🚀 Step-by-Step Implementation

### Step 1: Create the website files
1. Create `index.html` and `error.html` using any text editor (code is shown above).
2. Save both files in the `source-code` folder.

### Step 2: Create an S3 bucket
1. Sign in to the **AWS Management Console** and search for **S3**.
2. Click **Create bucket**.
3. **Bucket name:** `mari-website-2026` (must be globally unique).
4. **AWS Region:** Asia Pacific (Mumbai) `ap-south-1`.
5. Under **Block Public Access settings**, uncheck **Block all public access** and tick the acknowledgement box.
6. Leave other settings as default and click **Create bucket**.

📸 *Screenshots: `01-bucket-created.png`, `02-block-public-access-off.png`*

### Step 3: Upload the website files
1. Open the bucket and click **Upload**.
2. Click **Add files** and select `index.html` and `error.html`.
3. Click **Upload** and wait for the "Upload succeeded" message.

📸 *Screenshot: `03-files-uploaded.png`*

### Step 4: Enable static website hosting
1. Open the **Properties** tab and scroll to **Static website hosting**.
2. Click **Edit** and choose **Enable**.
3. Hosting type: **Host a static website**.
4. **Index document:** `index.html`  |  **Error document:** `error.html`.
5. Click **Save changes**.
6. Copy the **Bucket website endpoint** shown at the bottom of the section.

📸 *Screenshots: `04-edit-static-website-hosting.png`, `05-static-website-hosting-enabled.png`*

### Step 5: Add the bucket policy
1. Open the **Permissions** tab and scroll to **Bucket policy**, then click **Edit**.
2. Paste the policy from [`documentation/bucket-policy.json`](documentation/bucket-policy.json).
3. Click **Save changes**. The message "Successfully edited bucket policy" appears.

📸 *Screenshot: `06-bucket-policy.png`*

### Step 6: Test the website
1. Open the **Bucket website endpoint** URL in a browser.
2. The home page of the website loads successfully.

📸 *Screenshot: `07-live-website.png`*

---


## ✅ Testing and Verification

| Test | Expected Result | Status |
|------|-----------------|--------|
| Open website endpoint | Home page (`index.html`) loads | ✅ Passed |
| Public access via bucket policy | Anyone can read objects | ✅ Passed |
| Open a non-existing page, e.g. `/abc.html` | Custom `error.html` page shows |  ✅ Passed|

## 🧰 Troubleshooting

| Problem | Cause | Fix |
|---------|-------|-----|
| `403 Forbidden` | Public access blocked or policy missing | Turn off Block Public Access and add the bucket policy |
| `404 Not Found` | Wrong file name or index document | Ensure the file is named `index.html` and set as index document |
| Bucket name error | Name already taken or has capital letters | Use a unique, lowercase name |
| Policy not saving | Block Public Access is still on | Disable it first, then save the policy |

## 🔒 Security Considerations
- The bucket policy allows **only read access (`s3:GetObject`)**, nothing else.
- Public access is meant only for static, non-sensitive website content.
- Never store private data in a public bucket.
- The S3 website endpoint supports only HTTP. For production, use **CloudFront** with HTTPS and restrict bucket access.
- Account ID and personal identifiers were hidden (blurred) in the screenshots.

## 🧹 Cleanup
To avoid unwanted charges after the project:
1. Open the bucket → select all objects → **Delete**.
2. Go back to **Buckets** → select the bucket → **Delete**.

## 📚 Key Learnings
- How Amazon S3 buckets and objects work.
- How to host a static website without a web server.
- How bucket policies and Block Public Access control permissions.
- How to verify, troubleshoot, and clean up AWS resources.

## 🏁 Conclusion
The static website was successfully hosted on Amazon S3 and is accessible through the S3 website endpoint. This project built practical, hands-on knowledge of S3, static hosting, and access control on AWS.

---

<div align="center">

**Made by Shubham Akbari** | Intern ID: CIS258 | CodTech IT Solutions

</div>
