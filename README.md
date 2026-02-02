# Osdag Bridge Deck Designer

A web-based steel-concrete composite bridge deck designer developed for the [FOSSEE Osdag Project](https://osdag.fossee.in/).

## Overview

This application allows engineers and students to design and analyze composite bridge decks. It features real-time visualization of the cross-section and plan view as parameters are modified, ensuring immediate feedback on design decisions.

## Features

-   **Real-time Visualization**: Dynamic SVG rendering of bridge cross-sections and plan views.
-   **Interactive Inputs**: Easy-to-use control panel for geometric and material properties.
-   **Unit Support**: Toggle between Metric (meters) and Imperial (feet) display units.
-   **Auto-Save**: Progress is automatically saved locally to prevent data loss.
-   **Accessibility**: Includes a High Contrast mode for better visibility.
-   **Modern UI**: Built with a clean, responsive interface using generic design principles.

## Tech Stack

-   **Framework**: [React](https://react.dev/) + [Vite](https://vitejs.dev/)
-   **Language**: [TypeScript](https://www.typescriptlang.org/)
-   **Styling**: [Tailwind CSS](https://tailwindcss.com/)
-   **Components**: [shadcn/ui](https://ui.shadcn.com/)
-   **Icons**: [Lucide React](https://lucide.dev/)
-   **State Management**: React Context API
-   **Hosting**: Firebase Hosting

## Getting Started

### Prerequisites

-   Node.js (v18 or higher)
-   npm (v9 or higher)

### Installation

1.  Clone the repository:
    ```bash
    git clone https://github.com/your-username/osdag-bridge-deck-designer.git
    cd osdag-bridge-deck-designer
    ```

2.  Install dependencies:
    ```bash
    npm install
    ```

3.  Run the development server:
    ```bash
    npm run dev
    ```

## Build & Deploy

To build the project for production:

```bash
npm run build
```

To deploy to Firebase (requires Firebase CLI):

```bash
npm run build
firebase deploy --only hosting
```

## License

This project is part of the FOSSEE project at IIT Bombay.
