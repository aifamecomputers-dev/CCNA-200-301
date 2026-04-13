# CCNA 200-301 Simulator — Deployment Guide
## Hosting on Debian (LXC/Docker/VM)

### Option A: Simple Nginx (Recommended — 2 minutes)

```bash
# Install nginx
apt update && apt install nginx -y

# Copy simulator files
cp -r /path/to/ccna-simulator/* /var/www/html/

# Start nginx
systemctl enable nginx && systemctl start nginx

# Access at: http://YOUR_IP
```

### Option B: Python HTTP Server (Testing/Quick)

```bash
cd /path/to/ccna-simulator
python3 -m http.server 8080
# Access at: http://YOUR_IP:8080
```

### Option C: Docker Container

```dockerfile
FROM nginx:alpine
COPY . /usr/share/nginx/html
EXPOSE 80
```

```bash
docker build -t ccna-sim .
docker run -d -p 80:80 --name ccna ccna-sim
```

### Option D: Proxmox LXC (Your setup)

```bash
# In Proxmox LXC (Debian)
pct exec <CTID> -- bash -c "apt update && apt install nginx -y"
pct push <CTID> /local/path/ccna-simulator/index.html /var/www/html/index.html
pct push <CTID> /local/path/ccna-simulator/data/questions.js /var/www/html/data/questions.js
pct exec <CTID> -- systemctl start nginx
```

### Making it Public (Free Hosting Options)

1. **GitHub Pages** — Push to GitHub, enable Pages → instant public URL
2. **Netlify** — Drag-and-drop the folder → live at netlify.app URL
3. **Cloudflare Pages** — Connect GitHub, auto-deploys on push

### Adding More Questions

Edit `data/questions.js` and add to the `QUESTION_BANK` array:

```javascript
{
  id: 100,                           // unique ID
  domain: "Network Fundamentals",    // must match DOMAINS list
  topic: "OSI Model",               // subtopic label
  q: "Your question text?",         // the question
  opts: [                           // exactly 4 options, format: "A. text"
    "A. Option one",
    "B. Option two",
    "C. Option three",
    "D. Option four"
  ],
  ans: "B",                         // correct answer key(s)
  exp: "Explanation text...",       // shown after answering
  diff: "medium",                   // easy / medium / hard
  multi: true                       // OPTIONAL: true if multiple answers
}
```

For multiple correct answers: `ans: "BD"` and `multi: true`

### File Structure

```
ccna-simulator/
├── index.html          ← Main app (all-in-one)
├── data/
│   └── questions.js    ← Question bank (add questions here)
└── README.md           ← This file
```

### Progress Storage

User progress is saved in **browser localStorage** — no database needed.
Each user's scores persist across sessions on their own device.

For shared leaderboard/progress, you'd need a simple backend (Node.js + SQLite).
