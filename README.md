# 🏙️ Darpan — Smart Civic Issue Reporting System

🚀 Darpan is a civic-tech platform that enables citizens to **report real-world issues like potholes, broken street lights, and garbage**, while leveraging **image validation and community engagement** to ensure accurate and efficient issue resolution.

---

## 📌 Features

* 📸 **Smart Issue Reporting with Image Validation**
  Users can upload images of civic issues.
  Integrated image recognition ensures only **relevant images are accepted**, filtering out invalid submissions.

* 🧠 **Duplicate Issue Detection**
  Prevents multiple users from reporting the same issue by identifying and linking similar reports.

* 👍 **Community Upvoting System**
  Users can upvote issues to increase visibility and priority.

* 🧑‍💼 **Authority Dashboard**
  Authorities can:

  * View all reported issues
  * Filter by:

    * 🆕 Newest
    * 🔥 Most upvoted
    * ⚡ Active issues

* 🔄 **Issue Lifecycle Management**

  * Authorities can update issue status at different stages
  * Mark issues as **Resolved / Completed**
  * Automatically closes completed issues

* 📊 **Transparency & Accountability**

  * Tracks issue status from reporting to resolution
  * Improves communication between citizens and authorities

---

## 🛠️ Tech Stack

### 💻 Frontend

* HTML5
* CSS3
* JavaScript

### ⚙️ Backend

* Python (Flask)

### 🗄️ Database

* SQL / MongoDB

### 🤖 AI / Image Processing

* Image recognition for validation and filtering

---

## 🧩 System Architecture

* RESTful backend APIs to handle issue reporting and updates
* Image processing module for validating uploaded images
* Database to store:

  * Issues
  * Users
  * Votes
  * Status updates
* Dashboard system for authorities with filtering and sorting capabilities
* Deduplication logic to prevent redundant issue creation

---

## ⚡ Workflow

1. User reports an issue with image upload
2. Image validation system checks:

   * Relevance of the image
3. System verifies:

   * Whether similar issue already exists
4. If valid:

   * Issue is stored in database
5. Other users can:

   * Upvote the issue
6. Authority dashboard displays issues:

   * Sorted by priority or time
7. Authority updates issue status:

   * In Progress → Resolved → Completed
8. Once completed:

   * Issue is automatically closed

---



## ⚡ Getting Started

### 1️⃣ Clone the repository

```bash id="darpan1"
git clone https://github.com/ajay5689pal/Darpan.git
cd Darpan
```

### 2️⃣ Create virtual environment

```bash id="darpan2"
python -m venv venv
source venv/bin/activate   # (Windows: venv\Scripts\activate)
```

### 3️⃣ Install dependencies

```bash id="darpan3"
pip install -r requirements.txt
```

### 4️⃣ Configure database

* Setup SQL / MongoDB database
* Update credentials in configuration file

### 5️⃣ Run the application

```bash id="darpan4"
python app.py
```

---

## 🔐 Future Improvements

* 🔹 Real-time notifications for status updates
* 🔹 Geo-location based issue mapping (Google Maps integration)
* 🔹 AI-based severity detection of issues
* 🔹 Mobile app version
* 🔹 Cloud deployment (Azure / AWS)
* 🔹 Role-based authentication system

---

## 📈 Impact

* Enables **efficient communication between citizens and authorities**
* Reduces **duplicate reports and noise using AI validation**
* Improves **prioritization through community-driven upvotes**
* Promotes **transparency and faster resolution of civic issues**

---

## 🤝 Contributing

Contributions are welcome! Feel free to fork and submit pull requests.

---

## 📬 Contact

👤 Ajay Pal
📧 [Ajay5688pal@gmail.com](mailto:Ajay5688pal@gmail.com)
🔗 LinkedIn | GitHub

---

⭐ If you like this project, consider giving it a star!
