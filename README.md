# Impactor-2025 — Interactive Asteroid Impact & Mitigation Simulator 🚀🌍  

An interactive web-based tool that uses **real NASA and USGS datasets** to model asteroid impact scenarios, predict consequences, and evaluate potential mitigation strategies.  
Built with **React, Tailwind CSS, Leaflet, and Chart.js**, the simulator helps both the **public** and **decision makers** visualize asteroid threats and explore defense options.  

---

## 🌟 Features
- 📡 **Asteroid Data Integration** – Ingests NASA’s Near-Earth Object (NEO) datasets.  
- 🗺 **Impact Visualization** – Interactive map (Leaflet) showing projected asteroid impact zones.  
- 📊 **Impact Consequence Modeling** – Charts and metrics on energy release, crater size, and blast radius using USGS models.  
- 🛡 **Mitigation Strategies** – Simulate deflection methods (kinetic impactors, nuclear options, gravity tractors).  
- 🔄 **Scenario Customization** – Users can adjust asteroid size, velocity, impact angle, and defense approach.  
- 🌍 **Educational Tool** – Makes complex asteroid science accessible for learning and policy planning.  

---

## 🛠 Tech Stack
- **Frontend:** React + Tailwind CSS  
- **Mapping:** Leaflet.js  
- **Data:** NASA NEO API + USGS hazard models  
- **Charts:** Chart.js  
- **Build Tool:** Vite / Create React App  

---

## 🚀 Getting Started

### 1. Clone the repo
```bash
git clone https://github.com/DCP0001/Interactive-Asteroid-Impact-Mitigation-Simulator.git
cd impactor-2025-simulator
```

### 2. Install dependencies
```bash
npm install
```

### 3. Start development server
```bash
npm run dev
```

### 4. Build for production
```bash
npm run build
```

---

## 🌐 Live Demo (Optional)
👉 You can deploy this project easily with **Vercel, Netlify, or GitHub Pages**.  

---

## 📂 Project Structure
```
src/
 ├─ components/      # UI components
 ├─ data/            # NASA/USGS datasets (sample or fetched)
 ├─ hooks/           # Custom React hooks
 ├─ pages/           # Main pages (ImpactMap, Mitigation, About)
 ├─ utils/           # Simulation & math models
 └─ App.jsx          # Main entry
```

---

## 📊 Data Sources
- [NASA Near-Earth Object API](https://api.nasa.gov/)  
- [USGS Earth Impact Effects Program](https://impact.ese.ic.ac.uk/ImpactEarth/)  

---

## 🛡 Mitigation Models
- **Kinetic Impactor** – Redirect asteroid by high-speed spacecraft impact.  
- **Nuclear Option** – Use nuclear detonation to fragment or deflect asteroid.  
- **Gravity Tractor** – Use spacecraft gravity to alter asteroid’s trajectory.  

---

## 🤝 Contributing
Contributions are welcome!  
- Fork the repo  
- Create a new branch (`feature/your-feature`)  
- Submit a PR  

---

## 📜 License
MIT License © 2025
