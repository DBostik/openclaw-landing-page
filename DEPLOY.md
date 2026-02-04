# Quick Deployment Guide

## 🚀 Deploy to Vercel (5 Minutes)

### Option 1: Vercel CLI (Recommended)

1. **Install Vercel CLI**:
   ```bash
   npm i -g vercel
   ```

2. **Navigate to project**:
   ```bash
   cd "/Users/davebostik/Desktop/OpenClaw PDF Landing Page"
   ```

3. **Deploy**:
   ```bash
   vercel
   ```

4. **Follow prompts**:
   - Set up and deploy? **Y**
   - Which scope? Select your account
   - Link to existing project? **N** (first time)
   - Project name: `openclaw-landing`
   - In which directory is your code? `./`
   - Want to override settings? **N**

5. **Production deployment**:
   ```bash
   vercel --prod
   ```

### Option 2: Vercel Dashboard (Drag & Drop)

1. Go to [vercel.com](https://vercel.com)
2. Click "Add New Project"
3. Drag the entire project folder
4. Click "Deploy"

---

## 🌐 Custom Domain Setup

### Add Domain in Vercel

1. Go to your project in Vercel dashboard
2. Click "Settings" → "Domains"
3. Add domain: `openclaw.dbcrypt0.com`
4. Copy the DNS records provided

### Update DNS (Hostinger)

1. Log into Hostinger
2. Go to DNS Zone Editor
3. Add **A Record**:
   - Type: `A`
   - Name: `openclaw`
   - Points to: `76.76.21.21` (Vercel IP)
   - TTL: `14400`

**OR** add **CNAME Record**:
   - Type: `CNAME`
   - Name: `openclaw`
   - Points to: `cname.vercel-dns.com`
   - TTL: `14400`

4. Wait 5-30 minutes for DNS propagation

---

## ✅ Post-Deployment Checklist

- [ ] Test on mobile device (iPhone/Android)
- [ ] Verify all links work
- [ ] Add HighLevel form embed code
- [ ] Add YouTube video embed
- [ ] Test form submission flow
- [ ] Check page load speed
- [ ] Verify SSL certificate is active

---

## 📝 Integration Steps

### 1. Add HighLevel Form

In `index.html`, find:
```html
<div id="highlevel-form">
```

Replace the placeholder content with your HighLevel embed code.

### 2. Add YouTube Video

In `thank-you.html`, find:
```html
<div class="video-container">
```

Replace with:
```html
<div class="video-container">
  <iframe 
    src="https://www.youtube.com/embed/YOUR_VIDEO_ID" 
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" 
    allowfullscreen>
  </iframe>
</div>
```

---

## 🔧 Troubleshooting

### Domain not working?
- Check DNS propagation: [whatsmydns.net](https://www.whatsmydns.net)
- Verify DNS records in Hostinger
- Wait up to 48 hours (usually 5-30 minutes)

### Form not submitting?
- Verify HighLevel embed code is correct
- Check browser console for errors
- Test form in HighLevel dashboard first

### Page loading slow?
- Check image file sizes (should be optimized)
- Verify Tailwind CDN is loading
- Test on different network connection

---

## 📱 Testing URLs

**Local Testing**:
- Open `index.html` directly in browser
- Or use: `python3 -m http.server 8000`
- Visit: `http://localhost:8000`

**Production**:
- Vercel URL: `https://openclaw-landing.vercel.app`
- Custom domain: `https://openclaw.dbcrypt0.com`

---

## 🎯 Success Metrics to Track

Once live, monitor:
- Page load time (target: <2s)
- Mobile conversion rate
- Form submission rate
- Bounce rate
- Traffic sources (Twitter vs YouTube)

---

**You're ready to launch! 🚀**
