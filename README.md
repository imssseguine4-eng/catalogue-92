# El Eco del Ahorro - Static Blog

## Description

This is a clean, responsive, and SEO-optimised static blog built with pure HTML and CSS. The blog serves as an inspirational content hub for the main website, [cataloguethisweek.com](https://cataloguethisweek.com/), providing motivational analysis, conscious shopping strategies, and in-depth guides related to supermarket weekly circulars from around the world.

The project is designed to be lightweight, fast, and easy to maintain, with no reliance on JavaScript or external frameworks. The current theme is **"Nature Inspired"** with an **"Inspirational / Motivational"** tone of voice, and the content is written in **Spanish**.

## Features

-   **Fully Responsive:** Mobile-first design that renders beautifully across all devices.
-   **Nature-Inspired Theme:** A calming, organic design with an earthy color palette, soft edges, and the clean 'Montserrat' font to promote readability and a sense of well-being.
-   **SEO-Optimised:** Utilises semantic HTML tags (`<article>`, `<nav>`, `<aside>`), proper heading structure, and unique meta tags for each page to ensure high visibility on search engines.
-   **Pure HTML & CSS:** No JavaScript, guaranteeing fast loading times and simplicity.
-   **Consistent User Interface:** A unified header, layout, and footer across all pages for a professional and calming user experience.

## File Structure

-   `index.html`: The main homepage for the blog.
-   `styles.css`: A single CSS file containing all styles for the entire website.
-   `offers.html`: A sub-page providing a high-level overview of offers available on the main site.
-   `about.html`: A sub-page detailing the mission of El Eco del Ahorro.
-   `contact.html`: A sub-page with contact information.
-   `*.html` (e.g., `uk-asda-offers.html`): Individual article pages. Each page is a self-contained HTML file.

## How to Add a New Article

1.  **Create a New HTML File:** Duplicate an existing article file (e.g., `uk-asda-offers.html`) to use as a template. Name it descriptively using the format `country-brand-topic.html`.
2.  **Update Metadata:** In the `<head>` section, modify the `<title>`, `<meta name="description">`, and `<meta name="keywords">` in Spanish to reflect the new article's content.
3.  **Update the Article Header:** Change the `<h1>` title and the `.article-meta` paragraph (publication date, category link).
4.  **Write the Content:** Replace the content within the `.article-content` div with your new article in Spanish. Use `<h2>`, `<h3>`, `<p>`, `<ul>`, and `<ol>` tags for proper structure.
5.  **Update the Call-to-Action (CTA):** Modify the link and text in the `.cta-section` to point to the relevant page on cataloguethisweek.com.
6.  **Update Sidebars:** To enhance internal linking, open all other article pages and add a link to your new article in the "Análisis Inspiradores" widget within the `<aside>` sidebar.
7.  **Link from the Homepage:** Open `index.html` and add a new `<article class="article-card">` block within the `.articles-grid` section, linking it to your new HTML file. Remember to update the image, title (in Spanish), and excerpt.