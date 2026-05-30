#star create 
npx create-react-app my-portfolio
cd my-portfolio
#install
npm install styled-components react-router-dom
#project structure
my-portfolio/
├── public/
│   └── index.html
├── src/
│   ├── components/       # Reusable UI components
│   │   ├── Hero.jsx
│   │   ├── About.jsx
│   │   ├── Projects.jsx
│   │   ├── Skills.jsx
│   │   ├── Contact.jsx
│   │   ├── ProjectCard.jsx # Component for individual project cards
│   │   └── ...
│   ├── pages/            # Pages/Sections of your portfolio
│   │   ├── HomePage.jsx
│   │   ├── AboutPage.jsx
│   │   ├── ProjectsPage.jsx
│   │   ├── ContactPage.jsx
│   │   └── ...
│   ├── App.jsx           # Main application component
│   ├── App.css           # Global styles (optional)
│   ├── index.js          # Entry point
│   └── ...
├── package.json
└── ...