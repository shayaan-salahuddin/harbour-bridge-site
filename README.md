# Sydney Harbour Bridge Photography Guide

## Project Overview
This website prototype is a guide to the best photography spots around the Sydney Harbour Bridge. It features interactive elements like a day/night mode toggle and a carousel of spots with brief descriptions.

## Implementation Justifications

- **Design Choices**: The color scheme is neutral and minimalist to draw focus to the photography spots. The carousel layout organizes the spots in an accessible way, allowing users to scroll through each location. 
- **Toggle Button**: The day/night toggle button is prominently placed in the top-right corner to provide an immersive experience, allowing users to see different lighting perspectives from each location.
- **Font and Typography**: Montserrat was chosen for its modern look and readability, contributing to a clean and professional appearance.
- **Accessibility Considerations**: Alt text has been added for all images, and `aria-label` attributes are provided for interactive elements like the toggle switch to ensure the site is accessible to screen readers.


## Comparison with Wireframes

- **Carousel Layout**: The initial wireframe had a simple grid of images, but the final prototype includes a carousel to make the user experience more dynamic and visually engaging.
- **Positioning of Toggle Button**: In the wireframe, the toggle button was in the main content area, but in the prototype, it was moved to the top-right corner for easier access.
- **Responsive Adjustments**: While the wireframe focused only on desktop views, the prototype was adjusted for mobile responsiveness with media queries to ensure consistent experience across devices.

**Wireframe Screenshot:**
![Wireframe of Homepage](images/wireframe-homepage.png)
![Wireframe of Photospot](images/wireframe-photospot.png)

**Prototype Screenshot:**
![Prototype of Homepage](images/prototype-homepage.png)
![Prototype of Photospot](images/prototype-photospot.png)

Changes from the original wireframe include:
- Added carousel layout.
- Adjusted image sizes across pages.

## Iterations and User Feedback

- **Toggle Button Accessibility**: Feedback suggested adding a description for the toggle button. In response, an `aria-label="Toggle Day/Night Mode"` was added to improve accessibility for screen reader users.
- **Consistent Image Sizes**: Initially, the images across pages varied in size, which impacted the visual consistency. Adjustments were made to standardize image dimensions using CSS `max-height` and `object-fit: cover`.
- **User Feedback on Responsiveness**: Early feedback showed that the carousel was not fully responsive on other devices. This was corrected with media queries, making sure the layout adapts seamlessly to various screen sizes.

## References
- W3Schools. (n.d.). CSS Flexbox. W3Schools from https://www.w3schools.com/css/css3_flexbox.asp
- W3Schools. (n.d.). Semantic HTML. W3Schools from https://www.w3schools.com/html/html5_semantic_elements.asp
- W3Schools. (n.d.). CSS Positioning. W3Schools from https://www.w3schools.com/css/css_positioning.asp
- Mozilla Developer Network (MDN). (n.d.). CSS Animations. MDN Web Docs from https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Animations/Using_CSS_animations
- W3Schools. (n.d.). CSS Transitions. W3Schools from https://www.w3schools.com/css/css3_transitions.asp
- Chasing Light. (2021, February 26). Mrs Macquarie’s Chair and Sydney blue. Retrieved from https://chasinglight.photo.blog/2021/02/26/mrs-macquaries-chair-and-sydney-blue/
- Flickr. (n.d.). Sydney Harbour Bridge view from Milsons Point [Photograph]. Retrieved from https://www.flickr.com/photos/fplstudio/47829077771/in/photostream/
- YouTube. (n.d.). Create a Dark Mode Switch with HTML, CSS, JavaScript. Retrieved from https://youtu.be/_gKEUYarehE?si=4XpY0ktFaicz_1MM
- Genkin, G. (n.d.). Sydney Harbor Bridge from Milsons Point [Photograph]. Retrieved from https://www.genkin.org/cgi-bin/browse.pl/australia/sydney/hb
- Mapcarta. (n.d.). Observatory Hill, Sydney. Retrieved from https://mapcarta.com/16762260
- National Museum of Australia. (n.d.). Sydney Harbour Bridge opens. Retrieved from https://www.nma.gov.au/defining-moments/resources/sydney-harbour-bridge-opens
- Sydney New Year’s Eve. (n.d.). Bradfield Park and Mary Booth Reserve vantage points. Retrieved from https://www.sydneynewyearseve.com/vantage-points/bradfield-park-and-mary-booth-reserve/
- MDN Web Docs. (n.d.). JavaScript guide. Retrieved from https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide
- W3Schools. (n.d.). HTML DOM Document querySelector() Method. Retrieved from https://www.w3schools.com/jsref/met_document_queryselector.asp


## Annotated Screenshots
**Homepage with Carousel and Toggle Button:**
![Homepage Screenshot](images/prototype-homepage.png)
![Homepage Screenshot](images/prototype-carousel.png)
![Homepage Screenshot](images/prototype-about.png)
- **Day/Night Toggle**: Positioned at the top-right corner for easy access. The toggle switch allows users to view different lighting perspectives.
- **Carousel**: Each card represents a photography spot with day and night images. The carousel is responsive and provides a brief description of each location.

**Photography Spot Page Example (Circular Quay):**
![Circular Quay Page Screenshot](images/prototype-photospot.png)
- **Image Consistency**: The images are sized consistently for a uniform look across all pages.
- **Text Description**: Each spot includes a brief description to help users understand what they can expect from each view.

