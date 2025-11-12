# 🧩 Flask + MongoDB Integration Project

## 📘 Overview
This project demonstrates the integration of a **Flask web application** with **MongoDB Atlas**.  
The app allows users to **submit their name and email**, which are then stored in a **MongoDB database** hosted on the cloud.  

---

## 🚀 Features
- Flask web server setup  
- HTML form to collect user input  
- Data storage in MongoDB Atlas  
- Success confirmation page  
- Environment variable management using `.env`  

---

## 🛠️ Tech Stack
- **Frontend:** HTML (Flask templates)  
- **Backend:** Python (Flask)  
- **Database:** MongoDB Atlas  
- **Environment Management:** python-dotenv  

---

## 📂 Project Structure
flask-mongo-project/
│
├── app.py # Main Flask application file
├── data.json # Sample JSON data file
├── .env # MongoDB connection string (not to be shared publicly)
│
├── templates/ # HTML templates folder
│ ├── form.html # Form to submit user data
│ └── success.html # Success confirmation page
│
└── README.md # Project documentation

---

## ⚙️ Setup Instructions

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/Hashmi64/flask-mongo-project.git
cd flask-mongo-project
2️⃣ Create and Activate Virtual Environment
python -m venv venv
venv\Scripts\activate    # On Windows
# or
source venv/bin/activate # On Linux/Mac
3️⃣ Install Dependencies
pip install flask pymongo python-dotenv
4️⃣ Configure MongoDB Connection
Create a .env file in your project root and add:
MONGO_URI=mongodb+srv://<username>:<password>@cluster1.l6q66jz.mongodb.net/flaskdb?retryWrites=true&w=majority
Replace <username> and <password> with your MongoDB Atlas credentials.
▶️ Run the Application
python app.py
Visit http://127.0.0.1:5000 in your browser.
✅ Expected Output
1️⃣ Form Page
Users can enter their name and email address.
2️⃣ Success Page
Displays “Data submitted successfully” message.
3️⃣ MongoDB Atlas
Stored user data visible in flaskdb > users collection.

## 👨‍💻 Author
**Mosharib Ahmad Hashmi** 
💼 Solutions Architect | DevOps Engineer | Business Analyst  
📧 Email: mosharib@gmail.com  
💻 [GitHub](https://github.com/Hashmi64)  
🔗 [LinkedIn](https://www.linkedin.com/in/hashmi98)
