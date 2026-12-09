
# LinkedIn Post Creator 🚀

A simple, modern web application that allows users to create LinkedIn posts, upload images, and submit content to a Make.com webhook for automated processing.

---

## 📌 Project Overview

LinkedIn Post Creator is a lightweight frontend application built using HTML, CSS, and JavaScript.

Users can:
- Write LinkedIn post content.
- Upload an image directly from their device.
- Preview the selected image.
- Remove an uploaded image.
- Submit content and image to a Make.com webhook.
- Automate post processing using Make.com AI Agent.

## ✨ Features

### 1. Post Content
- Textarea for writing LinkedIn post content.
- Required field validation.
- Supports multi-line text.

### 2. Image Upload
- Upload images directly from the device.
- Supported formats:
  - JPG
  - JPEG
  - PNG
  - WEBP
- Maximum file size: 10 MB.
- Image preview before submission.
- Remove selected image option.
- Image upload is optional.

### 3. Make.com Integration
- Sends post data to a Make.com Custom Webhook.
- Uses HTTP POST with `multipart/form-data`.
- Sends text content and optional image file.
- Includes platform, source, and submission timestamp.

### 4. User Interface
- Modern dark theme.
- Responsive design.
- Image preview.
- Loading indicator.
- Success and error messages.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Styling and responsive UI |
| JavaScript | Form handling and webhook integration |
| Make.com | Workflow automation |
| Make AI Agent | LinkedIn content generation |
| LinkedIn | Final publishing platform |

---

## 📂 Project Structure

```text
linkedin-post-creator/
│
├── index.html
└── README.md
```

---

## ⚙️ Installation and Setup

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Open Project Folder

```bash
cd linkedin-post-creator
```

### Step 3: Run the Application

Open `index.html` directly in your browser.

Alternatively, use the VS Code Live Server extension.

---

## 🔗 Make.com Webhook Configuration

### Step 1: Create a Scenario

1. Log in to Make.com.
2. Create a new scenario.
3. Add the Webhooks module.
4. Select Custom Webhook.
5. Create a new webhook.
6. Copy the generated webhook URL.

### Step 2: Connect Webhook

Open `index.html` and locate:

```javascript
const WEBHOOK_URL = "YOUR_MAKE_WEBHOOK_URL";
```

Replace it with your Make.com webhook URL.

**Security note:** A webhook URL embedded in frontend JavaScript is publicly visible. For production, use a backend proxy instead.

### Step 3: Capture Sample Data

1. Click Run Once in Make.com.
2. Open the webpage.
3. Enter post content.
4. Upload an optional image.
5. Click Submit Post.
6. Check the webhook execution history.

### Step 4: Verify Incoming Data

The expected fields are:

| Field | Description |
|---|---|
| content | LinkedIn post text |
| platform | LinkedIn |
| source | PostFlow |
| submitted_at | Submission timestamp |
| image | Optional uploaded image file |

The image should arrive as a file payload. Verify its filename and file data in the webhook output bundle.

---

## 🤖 AI Agent Workflow

A possible Make.com automation workflow:

```text
Website
   |
   v
Custom Webhook
   |
   v
Validate Incoming Data
   |
   v
AI Agent
   |
   v
Generate Professional LinkedIn Post
   |
   v
Check Image Attachment
   |
   v
Upload Media (if image exists)
   |
   v
Create LinkedIn Post
   |
   v
Execution Result
```

### AI Agent Responsibilities

The AI Agent can:

- Correct grammar and spelling.
- Improve sentence structure.
- Generate an engaging opening hook.
- Maintain the original meaning.
- Add relevant keywords.
- Generate 3–5 relevant hashtags.
- Add a suitable call to action.
- Produce professional LinkedIn-ready content.

**Important:** The AI Agent should not invent achievements, statistics, qualifications, or facts.

---

## 🖼️ Image Processing

The frontend sends the image as a multipart file upload.

For LinkedIn image publishing:

1. Receive the uploaded file through Make.com.
2. Verify that the file data is available.
3. Use the appropriate media upload workflow.
4. Obtain the LinkedIn media identifier.
5. Attach the media identifier to the LinkedIn post.

An image URL or preview alone is not sufficient for LinkedIn media publishing.

---

## 🧪 Testing

Test the following scenarios:

| Test Case | Expected Result |
|---|---|
| Submit text only | Content reaches webhook |
| Submit text + image | Content and file reach webhook |
| Submit empty content | Validation message |
| Upload unsupported file | Error message |
| Upload image above 10 MB | Error message |
| Remove selected image | Preview disappears |
| Submit without image | Text-only request |

Verify the actual results in Make.com execution history.

A browser success response does not prove that the AI Agent completed its work or that LinkedIn published the post.

---

## 🐛 Troubleshooting

### 1. Webhook Not Receiving Data

- Verify the webhook URL.
- Ensure the Make scenario is active or listening with Run Once.
- Check the browser Network tab.
- Check Make.com execution history.

### 2. CORS or Network Error

A browser may block access to a webhook response because of CORS restrictions.

For reliable response handling, use a backend proxy that forwards the multipart request to Make.com and returns a proper HTTP response.

### 3. Image Not Received

- Check the webhook output bundle.
- Verify the `image` field.
- Confirm that the file data and filename are present.
- Check the Make module's file-handling configuration.

### 4. LinkedIn Image Not Published

- Confirm that the file reached Make.com.
- Verify the LinkedIn media upload step.
- Check that the correct media identifier is passed to the publishing module.
- Review LinkedIn permissions and module execution errors.

---

## 🌐 Deployment

The frontend can be hosted using:

- GitHub Pages
- Netlify
- Vercel

### GitHub Pages

1. Push the project to a GitHub repository.
2. Open repository Settings.
3. Select Pages.
4. Choose the deployment branch.
5. Save and wait for deployment.

For production deployments, avoid exposing the Make.com webhook URL in frontend code. Use a secure backend proxy with validation and rate limiting.

---

## 🔐 Security Considerations

- Do not expose private API keys in frontend JavaScript.
- Protect webhook endpoints from unauthorized submissions.
- Validate incoming content and uploaded files.
- Enforce file size limits on the server as well.
- Use a backend proxy for production.
- Avoid logging sensitive user information.

---

## 🚀 Future Improvements

- User authentication.
- Multiple image support.
- LinkedIn post scheduling.
- Post history and dashboard.
- AI-generated post suggestions.
- Post analytics.
- Backend API integration.
- Secure webhook proxy.

---

## 👨‍💻 Author

**Hemanth D**

Project: LinkedIn Post Creator

---

## 📄 License

This project is intended for learning, experimentation, and personal use.
