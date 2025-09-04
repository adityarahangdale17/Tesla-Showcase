# 🚗 Tesla Car Model Showcase Webpage

This project is a **modern, responsive webpage** that showcases Tesla cars, focusing on **Tesla Model X**.  
It includes smooth UI/UX design, an interactive interface, and a backend API to handle reservation requests.

---

## 📌 Features

- **Hero Section** with Tesla Model X image and title
- **Side Navigation Menu** to switch between car models (Model S, Model X, Model 3, Roadster, Semi Truck)
- **Car Specs Section** showing:
  - Top speed (+255 mph)
  - Acceleration (0-60 mph in 3s)
  - Range (520 miles)
- **Reserve Now Button** with hover animation
- **Responsive Design** (Desktop, Tablet, Mobile)
- Backend API to store reservation requests

---

## 🛠 Tech Stack

### Frontend:
- HTML5, CSS3 (TailwindCSS/SCSS)
- JavaScript (Vanilla JS or React)
- Smooth animations using CSS/JS

### Backend:
- Node.js + Express.js
- REST API for reservations
- MongoDB / MySQL (for storing reservation data)

### UI/UX:
- Designed using Figma / Adobe XD
- Minimal and modern dark theme
- Accessibility focused design

---

## 📂 Project Structure

```
Tesla-Showcase/
│
├── frontend/          # All HTML, CSS, JS or React components
├── backend/           # Express.js server, API endpoints
├── ui-ux/             # Wireframes, mockups, and design assets
└── README.md          # Project documentation
```

---

## 🔀 Branching Strategy

- **main** → Production-ready code
- **frontend** → UI & client-side development
- **backend** → API development & database integration
- **ui-ux** → Design files and prototypes

---

## 🚀 Getting Started

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/yourusername/tesla-showcase.git
cd tesla-showcase
```

### 2️⃣ Setup Frontend
```bash
cd frontend
npm install
npm run dev
```

### 3️⃣ Setup Backend
```bash
cd backend
npm install
npm start
```

---

## 📌 API Endpoint

| Method | Endpoint      | Description |
|-------|---------------|-------------|
| POST  | `/reserve`    | Stores reservation data |
| GET   | `/reservations` | Fetches all reservations (Admin only) |

---

## 🧪 Testing

- Test API with **Postman**
- Perform responsive testing using **Chrome DevTools**
- Check browser compatibility (Chrome, Firefox, Safari, Edge)

---

## 📦 Deployment

- **Frontend:** Vercel / Netlify  
- **Backend:** Render / Heroku  
- **Database:** MongoDB Atlas / Railway MySQL

---

## 📄 License

This project is open-source and available under the MIT License.

---

## 👨‍💻 Contributing

1. Fork the repository  
2. Create a feature branch  
3. Commit your changes  
4. Open a pull request  

---

## 🎯 Future Improvements

- Add 360° car view animation
- Add user authentication for reservation management
- Multi-language support

---

Made with ❤️ for learning and showcasing Tesla cars.
