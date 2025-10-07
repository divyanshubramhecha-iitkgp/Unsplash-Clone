# Unsplash Clone

A responsive, feature-rich clone of the Unsplash website, showcasing a feed of photos and illustrations with a modern, clean design.

---

## 🚀 Features

* **Responsive Layout:** Full responsiveness across desktop and mobile devices.
* **Dynamic Content Feed:** Implements a **Masonry grid layout** for an aesthetically pleasing photo feed.
* **Category Filtering:** Easily filter content using dynamic navigation tabs (e.g., Wallpapers, Nature, 3D Renders).
* **Interactive Overlays:** Photo cards feature on-hover overlays to quickly access like, collection, and download actions.
* **Sidebar Navigation:** A fixed, condensed sidebar on desktop for main navigation.
* **Theme Toggle:** Supports a **Dark Mode** with persistent preference saving using `localStorage` (only implemented on `illustration.html`).
* **Login/Signup Portal:** A dynamic, animated side-by-side Login and Sign Up form on a dedicated page.

---

## 🛠️ Tech Stack

* **HTML5:** Semantic structure for all pages.
* **CSS:** Custom styles for animations, layout logic (Masonry), and component styling.
* **Tailwind CSS:** A utility-first CSS framework for rapid and consistent styling.
* **JavaScript (Vanilla):** Powers the interactive elements, including:
    * Content filtering/rendering for the photo and illustration feeds.
    * Dynamic animations for the Login/Signup form.
    * Theme persistence and toggle functionality.
    * "Back to Top" button visibility and scrolling.

---

## 📂 Project Structure

The project consists of three main HTML pages:

| File Name | Description |
| :--- | :--- |
| `index.html` | The main **Photo Feed** page. |
| `illustration.html` | The dedicated **Illustration Feed** page. |
| `login.html` | The animated **Login/Sign Up** portal page. |

---

## 🏁 Getting Started

To run this project locally, simply clone the repository and open the HTML files in your web browser.

1.  **Clone the repository:**
    ```bash
    git clone [your-repo-link]
    ```
2.  **Navigate to the project directory:**
    ```bash
    cd unsplash-clone
    ```
3.  **Open the files:**
    Open `index.html` or `illustration.html` in your preferred web browser to view the application.