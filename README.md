# Pakorn Fudulyawajananont: portfolio

My personal portfolio site, covering my projects, research, awards and skills.

**Live site:** [pakornf.github.io](https://pakornf.github.io)

## About the site

The page opens with an interactive seat map, inspired by the YOLOv8s empty-seat detector I trained for AI Robotics Challenge 2026. Select a seat to fill or empty it, and the count updates. It's a sketch of the idea and doesn't run the model.

- Single `index.html` file with no framework or build step
- Responsive layout for desktop and phone
- Seat map works with a keyboard, and its animation is turned off for visitors who prefer reduced motion

## Built with

- HTML, CSS and JavaScript
- [Bai Jamjuree](https://fonts.google.com/specimen/Bai+Jamjuree), loaded from Google Fonts
- GitHub Pages for hosting

## Run it locally

```bash
git clone https://github.com/PakornF/PakornF.github.io.git
cd PakornF.github.io
```

Then open `index.html` in a browser.

## Make changes

| To change | Edit in `index.html` |
| --- | --- |
| Colours | The variables under `:root` at the top of the `<style>` section |
| Text and projects | The `<main>` section |
| Starting seat layout | The `layout` array in the `<script>` section (`1` is taken, `0` is empty) |

Push to the `main` branch and GitHub Pages updates the site, usually within a few minutes.

## Contact

[pfudul@gmail.com](mailto:pfudul@gmail.com) or [github.com/PakornF](https://github.com/PakornF)