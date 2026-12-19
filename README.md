# Garcon Receipts

A phone app for the crew to send receipt photos into Xero as **draft bills**, tagged with the job.

- App (GitHub Pages): https://garcongroup.github.io/garcon-receipts/
- Backend: Cloudflare Worker `garcon-receipts` (`worker/worker.js`)
- Setup steps: [worker/SETUP.md](worker/SETUP.md)

The app holds no secrets. Xero keys and the crew code live only in Cloudflare.
The Worker can only create DRAFT bills and attach photos. It never approves or pays anything.
