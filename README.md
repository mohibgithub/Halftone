# HALFTONE - 2026 Design Trends

<img width="1086" height="1448" alt="image" src="https://github.com/user-attachments/assets/0c368528-76d1-4380-93f9-23f575aaa85d" />


An interactive editorial showcase exploring five visual directions shaping brand design in 2026. The experience is presented as a full-screen horizontal story, pairing art direction and motion with short notes on how each trend can be used.

🌐 **Live website:** [halftone.designwavee.com](https://halftone.designwavee.com/)

## Explore the experience

The presentation moves through eight full-screen panels:

1. **Cover** — an animated image band introduces the report.
2. **Surveillance graphics** — timecodes, tracking boxes and control-room imagery.
3. **Naive illustration** — loose, playful marks and imperfect forms.
4. **Punk / grunge** — layered, tactile imagery inspired by zines.
5. **Curated objects** — a collection-like arrangement of objects and references.
6. **Distorted portraits** — expressive, digitally warped portraits.
7. **Consultation** — an invitation to choose a direction and start a conversation.
8. **Studio footer** — trend index, studio details and contact information.

## Features

- Full-screen horizontal navigation with an animated progress line.
- Navigation links for jumping between trend chapters.
- Wheel, trackpad, keyboard, touch-swipe and mouse-drag navigation.
- Draggable collage pieces on the trend panels.
- A looping cover image strip that slows when hovered.
- Responsive layouts and reduced-motion support.
- An inquiry modal with basic required-field and email validation.

## Run locally

### Requirements

- Node.js 20.19+ or 22.12+
- npm

### Setup

```bash
git clone https://github.com/mohibgithub/Halftone.git
cd Halftone
npm install
npm run dev
```

Vite prints the local development URL in the terminal. The project does not need a Gemini API key to display this experience; the `.env.example` file is retained for the original AI Studio scaffold.

## Available commands

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server on port 3000. |
| `npm run build` | Create a production build in `dist/`. |
| `npm run preview` | Preview the production build locally. |
| `npm run lint` | Run the TypeScript compiler without emitting files. |

## How it works

The experience is authored in `index.html`: its markup, visual styles and interaction controller live together in that file. Vite serves the page during development and produces the deployable site when you run the build command. The repository also includes the React and TypeScript starter files under `src/` from the original project scaffold.

The art panels use remotely hosted image sheets. The page crops individual images from those sheets with CSS background positioning, so the original image compositions can be arranged as draggable pieces without shipping a separate file for every crop. Google Fonts supplies Lexend and Pinyon Script.

## Interaction guide

- Scroll vertically or horizontally, or use a trackpad, to move through the panels.
- Use **← / ↑** and **→ / ↓** (also Page Up / Page Down) to navigate by keyboard.
- Swipe horizontally on touch screens, or drag the page with a mouse.
- Drag collage images to rearrange them within the current panel.
- Use the chapter navigation and footer links to jump to a section.
- Open **Let's talk** to view the inquiry form; press **Escape** or click outside the dialog to close it.

## Inquiry form behavior

The current form is a front-end demonstration. Submitting valid fields displays a confirmation message in the browser; it does not send an email or save the inquiry to a server. Connect a form service or backend before using it to collect real project requests.

## Deployment

Run `npm run build` and publish the generated `dist/` directory with any static hosting provider. Configure the host to serve `index.html` at the site root.

## Credits and licensing

The interface uses Google Fonts and image assets hosted through Higgsfield's image delivery service. Confirm the applicable rights for those assets before redistributing or using them commercially. No project-specific license is included yet.
