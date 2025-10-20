
# Konfeks One‑Pager — Clean Restart (Next.js + Tailwind)

Fresh copy with:
- EN/ES/DE only (no TR)
- Hubs: TR • UZ • CN (Turkey all + fastest & quantity freedom; Uzbekistan cotton-based; China polyester activewear)
- Core markets include USA
- Client names removed
- Mobile menu fixed
- Contact: info@konfeks.net
- hreflang alternates for en/es/de

## Start fresh
1) Delete your old project folder to avoid conflicts.
2) Unzip this folder.
3) In a terminal inside the folder:
   npm install
   npm run dev
4) Open http://localhost:3000  (/, /es, /de)

## If something breaks
- Reset build:
  rm -rf node_modules .next
  npm install
  npm run dev
- Use a different port:
  npm run dev -- -p 3001
- Check Node.js is 18+:
  node -v

## Deploy on Vercel
- Push to GitHub → Import to Vercel → Deploy.
- Add konfeks.net and www.konfeks.net under Project → Settings → Domains.
