# Deployment Guide: OpenClaw Landing Page to Vercel

This guide will walk you through deploying your landing page to Vercel and setting up the custom subdomain `openclaw.dbcrypt0.com`.

---

## Prerequisites

- [ ] Landing page files built by front-end designer (`index.html`, `thank-you.html`)
- [ ] HighLevel form embed code integrated
- [ ] All assets (logos, images) in the `public/` folder
- [ ] Vercel account (free tier is fine)
- [ ] Access to your domain registrar (where `dbcrypt0.com` is managed)

---

## Step 1: Prepare Your Project

### 1.1 Verify File Structure
Your project should look like this:

```
OpenClaw PDF Landing Page/
├── index.html
├── thank-you.html
├── public/
│   ├── logo.png
│   └── openclaw-logo-text.png
├── vercel.json (optional)
└── PLAN.md
```

### 1.2 Create `vercel.json` (if not already created)
Create a file called `vercel.json` in the root directory:

```json
{
  "cleanUrls": true,
  "trailingSlash": false
}
```

This ensures clean URLs like `/thank-you` instead of `/thank-you.html`.

---

## Step 2: Deploy to Vercel

### Option A: Deploy via Vercel CLI (Recommended)

**2.1 Install Vercel CLI**
```bash
npm install -g vercel
```

**2.2 Login to Vercel**
```bash
vercel login
```
Follow the prompts to authenticate.

**2.3 Deploy**
Navigate to your project folder:
```bash
cd "/Users/davebostik/Desktop/OpenClaw PDF Landing Page"
vercel
```

**2.4 Follow the Prompts**
- Set up and deploy? **Y**
- Which scope? (Select your account)
- Link to existing project? **N**
- What's your project's name? `openclaw-landing`
- In which directory is your code located? `./`
- Want to override settings? **N**

Vercel will deploy and give you a URL like: `https://openclaw-landing.vercel.app`

---

### Option B: Deploy via Vercel Dashboard (Alternative)

**2.1 Go to Vercel Dashboard**
Visit: https://vercel.com/new

**2.2 Import Project**
- Click "Add New" → "Project"
- Select "Import Git Repository" OR "Deploy from a folder"
- If using folder: Drag and drop your project folder

**2.3 Configure Project**
- Project Name: `openclaw-landing`
- Framework Preset: **Other** (since it's plain HTML)
- Root Directory: `./`
- Build Command: (leave empty)
- Output Directory: (leave empty)

**2.4 Deploy**
Click "Deploy" and wait for it to finish.

---

## Step 3: Set Up Custom Domain

### 3.1 Add Domain in Vercel

**In Vercel Dashboard:**
1. Go to your project (`openclaw-landing`)
2. Click **Settings** → **Domains**
3. Click **Add Domain**
4. Enter: `openclaw.dbcrypt0.com`
5. Click **Add**

Vercel will show you DNS records to configure.

---

### 3.2 Configure DNS Records

**You'll need to add a CNAME record in your domain registrar (likely Hostinger).**

**Vercel will show you something like:**
- **Type:** CNAME
- **Name:** `openclaw`
- **Value:** `cname.vercel-dns.com`

**Steps to add in Hostinger (or your registrar):**

1. **Login to Hostinger** (or wherever `dbcrypt0.com` is managed)
2. **Go to DNS Zone Editor**
   - Navigate to: Domains → `dbcrypt0.com` → DNS / Name Servers
3. **Add CNAME Record**
   - Type: `CNAME`
   - Name: `openclaw`
   - Points to: `cname.vercel-dns.com`
   - TTL: `3600` (or default)
4. **Save Changes**

**DNS Propagation:**
- Can take 5 minutes to 48 hours (usually ~10-30 minutes)
- Check status at: https://dnschecker.org

---

### 3.3 Verify Domain in Vercel

**Back in Vercel:**
1. Wait for DNS to propagate
2. Vercel will automatically verify the domain
3. Once verified, you'll see a green checkmark
4. SSL certificate will be auto-provisioned (free via Let's Encrypt)

**Your site will now be live at:**
- `https://openclaw.dbcrypt0.com` ✅

---

## Step 4: Test Your Deployment

### 4.1 Test on Desktop
- Visit `https://openclaw.dbcrypt0.com`
- Check all sections load correctly
- Test form submission (if HighLevel is integrated)
- Verify redirect to `/thank-you` page works

### 4.2 Test on Mobile
- Open on iPhone (Safari)
- Open on Android (Chrome)
- Check responsive design at different screen sizes
- Test form on mobile (tap targets, keyboard behavior)

### 4.3 Test All Links
- [ ] Twitter/X link → `https://x.com/DBCrypt0`
- [ ] YouTube link → `https://youtube.com/@DBCryptoCorner?sub_confirmation=1`
- [ ] Main site link → `https://www.dbcrypt0.com`
- [ ] Hostinger affiliate link (on thank-you page)

### 4.4 Check Performance
- Run PageSpeed Insights: https://pagespeed.web.dev/
- Target: 90+ on mobile, 95+ on desktop
- Check Core Web Vitals (LCP, FID, CLS)

---

## Step 5: Integrate HighLevel Form

**If you haven't already:**

### 5.1 Create Form in HighLevel
1. Login to HighLevel
2. Go to **Sites** → **Forms**
3. Create new form: "OpenClaw PDF Opt-In"
4. Fields: Name, Email
5. **Redirect URL:** `https://openclaw.dbcrypt0.com/thank-you`
6. Copy the embed code

### 5.2 Add Embed Code to `index.html`
1. Open `index.html`
2. Find the `<div id="highlevel-form"></div>` placeholder
3. Replace it with your HighLevel embed code
4. Save the file

### 5.3 Redeploy
```bash
vercel --prod
```

Or push changes to Git if using Git integration.

---

## Step 6: Final Checks

- [ ] Landing page loads at `openclaw.dbcrypt0.com`
- [ ] SSL certificate is active (https://)
- [ ] Form submits successfully
- [ ] Redirect to thank-you page works
- [ ] All links functional
- [ ] Mobile responsive
- [ ] Fast load times (<2s on mobile)
- [ ] SEO meta tags present (check with View Source)

---

## Troubleshooting

### Issue: Domain not resolving
- **Solution:** Check DNS propagation at https://dnschecker.org
- Wait 30-60 minutes and try again
- Verify CNAME record is correct in domain registrar

### Issue: SSL certificate error
- **Solution:** Vercel auto-provisions SSL, but it can take 10-20 minutes
- If it persists, remove and re-add the domain in Vercel

### Issue: Form not submitting
- **Solution:** Check HighLevel embed code is correct
- Verify redirect URL in HighLevel matches your thank-you page
- Test form in HighLevel dashboard first

### Issue: Slow load times
- **Solution:** Optimize images (convert to WebP)
- Use Tailwind CDN or purge unused CSS
- Lazy load images below the fold

---

## Post-Launch

### Share Your Landing Page
- [ ] Tweet the link on Twitter/X
- [ ] Add to YouTube video descriptions
- [ ] Pin tweet with the link
- [ ] Add to Twitter bio (if space)

### Monitor Performance
- Check HighLevel dashboard for form submissions
- Monitor Vercel analytics (if enabled)
- Track conversion rate (visits vs. opt-ins)

### Future Updates
To update the page:
1. Edit `index.html` or `thank-you.html` locally
2. Run `vercel --prod` to redeploy
3. Changes go live in ~30 seconds

---

## Need Help?

If you get stuck during deployment, start a new chat with me (@architect) and I'll walk you through the specific issue. Bring:
- Screenshots of any errors
- Your current step in this guide
- What you've tried so far

---

**You're ready to deploy! 🚀**
