# Sri Srinivasa Kalyanam — Event Registration

This project is a modern, devotional event registration app built with Next.js + TailwindCSS and MongoDB. It generates branded QR codes and can send WhatsApp messages via the WhatsApp Cloud API.

Environment variables (create a `.env.local`):

```
MONGODB_URI=your_mongodb_connection_string
MONGODB_DB=tk_db
NEXT_PUBLIC_BASE_URL=https://your-deployed-domain.vercel.app
WHATSAPP_TOKEN=your_whatsapp_cloud_token
WHATSAPP_PHONE_NUMBER_ID=your_whatsapp_phone_number_id
```

Install & run locally:

```bash
cd /Users/arun/Desktop/tk
npm install
npm run dev
```

Deploy:
- Frontend/API: Vercel (recommended) — push this repo and set env vars in Vercel dashboard.
- Database: MongoDB Atlas

Notes:
- The WhatsApp Cloud API integration requires a valid token and phone number id.
- `sharp` is used to convert SVG to PNG for QR codes; it may need build tools on macOS.
# thirukalayanam
