# Profile Card (Vanilla Web)

A clean, responsive Profile Card component built using vanilla HTML and CSS.

![Profile Card](./images/desktop-design.jpg)

## Key Features & Benefits

- **Clean and Simple:** Built using only vanilla HTML and CSS for a lightweight, dependency-free component.
- **Responsive Design:** Mobile-first approach with optimized layouts for both mobile and desktop viewports.
- **Polished UI:** Subtle shadow, rounded corners, and centered layout for an elegant card presentation.
- **Accessible:** Semantic HTML structure and offscreen captions for assistive technologies.
- **Easy to Integrate:** Drop the `index.html`, `style.css`, and the `images/` folder into any project—no build step required.
- **Customizable:** Simple class structure and CSS variables make swapping copy, images, and colors straightforward.

## Prerequisites & Dependencies

- A web browser (Chrome, Firefox, Safari, Edge) to view the component.
- A text editor or IDE to edit `index.html` and `style.css` (e.g., VS Code).
- (Optional) A local server for consistent asset loading (recommended)

## Installation & Setup Instructions

1. **Clone or download the repository** (or copy the project folder locally):

```bash
git clone https://github.com/syntaxSangoma/profile-card-vanilla-09
```

```bash
cd profile-card-vanilla-09
```

2. **Open the project** in your editor and open `index.html` in the browser:

- Double-click `index.html` or open it from your editor.
- Or serve the folder using a simple local server (recommended for consistent image loading).

## Usage Examples

This component is a profile card template. To customize the card, edit `index.html` and `style.css`.

- Replace the profile image at `./images/image-victor.jpg` with your own image.
- Update the name and age in the `.profile-card__name-age` markup.
- Change the location text inside the `.profile-card__location` element.
- Update the stats in `.profile-card__stats` using the `.profile-card__value` and `.profile-card__label` elements.

Example: Update the displayed name and age:

```html
<h1 class="profile-card__name-age center nowrap">
	Victor Crest <span>26</span>
</h1>
```

Example: Update a stat (Followers):

```html
<div class="profile-card__stat">
	<h2 class="profile-card__value center">80K</h2>
	<p class="profile-card__label center">Followers</p>
</div>
```

## Configuration Options

Most visual changes live in `style.css`. Typical customization points:

- **Colors & Palette:** Edit CSS custom properties (variables) at the top of `style.css` under `:root`:
	- `--MAIN-BG` for the page background
	- `--CARD-BG` for the card background
	- `--NAME-CLR`, `--VALUE-CLR`, `--LABEL-CLR` for text colors
- **Typography:** Change the `--FF` font import (currently `Kumbh Sans`) in the `@import` statement.
- **Card Size & Spacing:** Adjust `.profile-card` width, padding, and inner element dimensions to fit your layout.
- **Profile Image Stroke & Position:** Tweak `.profile-card__profile-image` border and `top` offset to adjust positioning.
- **Responsive Breakpoints:** The mobile design applies by default; desktop styles activate at `992px` and above. Update that media query if needed.

## Contributing Guidelines

Contributions are welcome. Suggested flow:

1. Fork the repository.
2. Create a feature branch (e.g., `feature/dark-mode`, `fix/responsive-padding`).
3. Make focused commits and push to your fork.
4. Open a pull request describing your changes.

## License

License not specified.

## Acknowledgments

- Google Fonts for the `Kumbh Sans` font used in this project.
