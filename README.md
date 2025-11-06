Sopsic
Sopsic is a music streaming website inspired by JioSaavn and Spotify. It provides a sleek user interface for users to stream music and download tracks directly from the JioSaavn library using the JioSaavn API.

Features
Stream millions of songs from the JioSaavn library.
Download music directly to your device.
User interface inspired by JioSaavn and Spotify for a modern and intuitive experience.
Search for songs, albums, artists, and playlists.
Create and manage custom playlists.
Tech Stack
Frontend: Next.js 15 (App Router) with JavaScript
Backend: JioSaavn API integration
Styling: TailwindCSS for a responsive and visually appealing UI
State Management: Context API or Zustand (optional, depending on complexity)
Deployment: Vercel or Netlify
Installation and Setup
Clone the Repository:

git clone https://github.com/YOUR_USERNAME/sopsic.git
cd sopsic
Install Dependencies:

npm install
Environment Variables:

Create a .env.local file in the root directory and add the following variables:

JIOSAAVN_API_BASE_URL=https://saavn.dev/api
NEXT_PUBLIC_API_KEY=your_api_key_here
Run the Development Server:

npm run dev
The website will be available at http://localhost:3000.

Build for Production:

npm run build
npm start

