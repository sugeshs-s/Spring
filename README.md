# PulseWorks AI

## Local development with MongoDB

1. Start your local MongoDB server.
2. Copy `.env.example` to `.env` and replace `JWT_SECRET` with a private random value of at least 32 characters. The default MongoDB URI uses `mongodb://127.0.0.1:27017/pulseworks`.
3. Add your Cloudinary cloud name, API key, and API secret to `.env`. Find these in your Cloudinary Console dashboard. Keep the API secret private; it is only read by the server.
4. Install dependencies with `npm install`.
5. Run `npm run dev`. This starts both the MongoDB API and the website; open the URL printed by Vite.

After signing in or registering, users land on their dashboard, where they can see their saved tasks and create new ones. Registration accepts an optional JPEG, PNG, or WEBP profile photo up to 5 MB. The server uploads it to Cloudinary and stores its secure URL with the user in MongoDB's `users` collection. Passwords are stored as bcrypt hashes. Tasks are stored in the `tasks` collection and linked to the account that created them; task creation requires signing in.
