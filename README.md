# Elite Portfolio – Premium React Developer Template

Elite Portfolio is a high-end, editorial-style personal portfolio website built with **React** and styled using **Tailwind CSS**. Designed around a sleek "digital void" cyber-aesthetic, it utilizes an eye-catching bioluminescent neon color scheme, asymmetrical grid layouts, and minimalist typography to help digital creators, developers, and designers make an upscale statement.

---

## 🚀 Key Features

*   **Premium Dark UI:** Sleek, high-performance dark aesthetic with neon glowing typography details.
*   **Dynamic Data Architecture:** Projects are completely separate from UI components, managed entirely through a clean JSON database layer.
*   **Smart Clipboard CTA:** A customizable interactive contact action that copies the email address instantly to the user's clipboard on click.
*   **Fully Responsive Layout:** Rigorously engineered asymmetrical desktop layout that collapses smoothly into a clean, mobile-first design.
*   **Lucide React Icons:** Light-weight vector icons integrated seamlessly using Tailwind's reactive design patterns.

---

## 🛠️ Installation & Setup

Ensure you have [Node.js](https://nodejs.org/) installed on your machine.

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/your-username/elite-portfolio.git](https://github.com/your-username/elite-portfolio.git)
   cd elite-portfolio

1. Install dependencies:
   npm install


2. Run the local development server:
   npm run dev


3. Build for production:
   npm run build


   ⚙️ Customization Guide

This template is designed so that you rarely have to touch the hardcoded structural layouts to make it uniquely yours. Below is the step-by-step blueprint on how to customize your site data:


### 2. Changing the Copy on the Hero Section
To adjust the main typographic text or core design philosophy statements displayed upon loading the site, modify the configuration array inside the hero component.

*   **File to Edit:** `src/components/front.jsx`

Locate the `desarr` array at the top of the component and safely swap out the text values to reflect your custom messaging:
```jsx
const desarr = [
    {
        des1: "Your custom specialty statement detailing your unique technical and creative skill intersection.",
        phil: "CORE PHILOSOPHY", // Main title label for your philosophy block
        des2: "Your specific design methodology statement explaining how you approach user journeys and technical execution."
    }
]



1. Changing Project Text, Images & Links:

All project elements in the portfolio section are rendered dynamically from a JSON data source file. You don't need to touch the frontend layout in Pcards.jsx to update your work grid.

File to Edit: src/data/projects.json

Images Directory: Place your images inside the public/ directory (e.g., public/my-project.png), then map them relatively into the JSON file.

Simply update the array attributes inside projects.json:

[
  {
    "id": "1",
    "img": "./my-project.png", 
    "name": "YOUR CUSTOM PROJECT TITLE",
    "des": "A description detailing the technical parameters, architecture choices, and impact of your work.",
    "link": "https://yourprojectlink.com"
  }
]

💡 Note: The layout requires exactly 4 distinct project items inside the JSON array to form the optimal staggered masonry-grid layout seen in standard layouts.


2. Changing the Copy on the Hero Section
To adjust the main typographic headings or statements displayed upon initially loading the site, adjust the static text tags directly inside the hero banner component.

File to Edit: src/components/front.jsx

Open the file and update the following text layers safely to match your professional identity:

Sub-Headline Line: Change <p className='...'>DIGITAL ARCHITECTURE & HUMAN LOGIN</p>

Core Philosophy: Update the paragraph directly sitting under the <h2>CORE PHILOSOPHY</h2> marker block.

3. Setting Up Your Personal Email (Clipboard Link)
The primary layout call-to-action is a radial-gradient action button that copies an email directly onto the visitor's clipboard and reacts gracefully upon success.

File to Edit: Wherever you call the component (typically App.jsx or your main assembly grid page).

Simply update the email prop string exposed on the <StartCollaborationButton /> instance:
<StartCollaborationButton copiedLabel="Copied!" email="hello@youremail.com" label="Start collaboration"/>


4. Updating the Profile Image, Capabilities, and Awards
The bio section populates everything from a structured local state array. To swap out your personal bio image, professional capability listings, or awards history, look here:

File to Edit: src/components/about.jsx

Locate the arr array at the top of the component and swap the string properties:

JavaScript
const arr = [
    {
        img: "./your-profile-pic.jpg", // Store in the public/ folder
        des1: "Your primary background description goes here...",
        des2: "Your professional methodology statement goes here...",
        capabilities: ["Frontend Engineering", "Full-Stack Web Dev", "UI Design", "SEO Strategy"],
        awards: ["Accolade 1", "Accolade 2", "Accolade 3"]
    }
]


5. Modifying Footer Social Links
To point the footer links to your official active socials channels:

File to Edit: src/components/footer.jsx

Locate the links object collection array inside the file wrapper and change the standard URL targets:

JavaScript
const links = [
    { id: 1, name: "FACEBOOK", url: "https://facebook.com/yourprofile" },
    { id: 2, name: "INSTAGRAM", url: "https://instagram.com/yourprofile" },
    { id: 3, name: "TWITTER", url: "https://x.com/yourprofile" },
    { id: 4, name: "LINKEDIN", url: "https://linkedin.com/in/yourprofile" }
]


📦 Project Dependencies

The site core depends natively on these specific packages:

react / react-dom - UI Engine framework base.

tailwindcss - Comprehensive layout typography & grid utility system.

lucide-react - UI icon library package.