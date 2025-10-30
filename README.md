# 🌍 Family Travel Tracker

A simple web application where users can *add family members* and *track the countries they have visited* just by entering the country name.  
The visited countries are visually highlighted on the map.

---

## 🚀 Features
- ➕ Add new family members  
- 🌏 Add visited countries for each member  
- 👀 View which countries each member has visited  
- 💾 Data stored in PostgreSQL database  
- 🧩 Clean and simple UI built with EJS templates  

---

## 🛠 Technologies Used

| Layer | Technology |
|--------|-------------|
| **Frontend** | HTML, CSS, EJS |
| **Backend** | Node.js, Express.js |
| **Database** | PostgreSQL |
| **Hosting (Optional)** | Vercel (Frontend + Backend deployment) |

---

## 📂 Project Structure

project-folder/
├── public/ # CSS, images
├── views/ # EJS templates
├── node_modules/
├── first.js # Main server file (Express + PostgreSQL)
├── package.json
├── .gitignore
└── README.md

## ▶ How to Run Locally

1. *Clone the repository*

git clone https://github.com/your-username/family-travel-tracker.git

2. *Install dependencies*

npm install

3. **Create .env file**
(Add your PostgreSQL credentials)

DB_HOST=your_host 
DB_USER=your_user 
DB_PASSWORD=your_password 
DB_DATABASE=your_db_name 
DB_PORT=5432

4. *Start the server*

npm start

5. Open the browser and visit:

http://localhost:3000

---

## ✨ Author

*Triveni*  
If you like this project, give it a ⭐ on GitHub!
