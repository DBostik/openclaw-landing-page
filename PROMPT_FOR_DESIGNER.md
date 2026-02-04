# Optimized Prompt for Front-End Designer

**Copy and paste this entire prompt into a new chat with the @front-end designer skill:**

---

I need you to build a high-converting, mobile-first landing page for my digital product: **"The Non-Technical Creator's OpenClaw Survival Guide"** (a free PDF giveaway).

## Project Context
This is a lead capture page that will be linked from Twitter and YouTube. The primary audience is mobile users (gym-goers, on-the-go creators). The page must integrate with a HighLevel opt-in form and be deployed to Vercel at `openclaw.dbcrypt0.com`.

---

## Tech Stack Requirements

**Use HTML + Tailwind CSS + Vanilla JavaScript**

**Why not React?**
- This is a static landing page with minimal interactivity
- Faster load times are critical for mobile SEO and conversions
- Easier deployment to Vercel (no build step)
- Better Core Web Vitals scores

**Deliverables:**
1. `index.html` - Main landing page
2. `thank-you.html` - Post-submission success page
3. `vercel.json` - Deployment configuration (if needed)
4. Any custom CSS/JS files (if needed beyond Tailwind CDN)

---

## Design Aesthetic

**Theme:** Dark mode, AI/tech-focused, modern dashboard aesthetic

**Color Palette:**
- Background: `#0a0a0a` (deep black) / `#1a1a1a` (charcoal)
- Text Primary: `#ffffff`
- Text Secondary: `#a0a0a0`
- Accent 1: `#ff4444` (OpenClaw red - from logo)
- Accent 2: `#00d9ff` (cyan/electric blue)
- Accent 3: `#8b5cf6` (purple for CTAs)
- Glassmorphism: `rgba(255, 255, 255, 0.05)` with `backdrop-filter: blur(10px)`

**Typography:**
- Use Google Fonts: **Inter** or **Outfit** (modern, readable)
- Headings: Bold/Semibold
- Body: Regular weight, 16px (14px on mobile)

**Visual Effects:**
- Glassmorphism cards with subtle border glows
- Smooth hover transitions (scale, glow intensity)
- Fade-in animations on scroll
- Gradient buttons with hover states
- Neon accent borders on key elements

**Responsive Design:**
- **Mobile-first approach** (design for 375px iPhone first)
- Breakpoints: 320px (mobile), 768px (tablet), 1024px (desktop)
- Test on actual mobile devices (Safari iOS, Chrome Android)

---

## Brand Assets

**Logos:**
- DBCrypt0 Logo: `public/logo.png` (gold/silver hexagon tech logo)
- OpenClaw Logo: `public/openclaw-logo-text.png` (red claw mascot)

**Social Icons:**
- Twitter/X icon (link to `https://x.com/DBCrypt0`)
- YouTube icon (link to `https://youtube.com/@DBCryptoCorner?sub_confirmation=1`)

---

## Page 1: Main Landing Page (`index.html`)

### Section 1: Hero
- **Headline:** "STOP NUKING YOUR AI AGENTS."
- **Sub-headline:** "The survival guide for non-technical creators to master OpenClaw without the technical headaches."
- **Visual:** Display OpenClaw logo prominently
- **Design:** Full-width hero with centered text, gradient background

### Section 2: Lead Capture Form
- **Container:** Glassmorphism card with neon purple border glow
- **Form Placeholder:** Create a styled `<div id="highlevel-form"></div>` container
  - Add placeholder text: "HighLevel form will be embedded here"
  - Style it to match the dark theme with proper padding
  - Ensure mobile-friendly spacing
- **CTA Button (if form doesn't have one):** "Get Your Free Guide" (purple gradient, hover glow effect)
- **Note:** I will provide the HighLevel embed code later - just make the container ready

### Section 3: The Alfred Story
- **Header:** "The Ghost in the Machine: The Alfred Story"
- **Sub-headline:** "Why I almost walked away from AI agents forever."
- **Icon:** ⚠️ Warning icon (styled with neon glow)
- **Content:**

> Last week, I had it all figured out. I had a custom-built agent named Alfred. He knew my brand, my business goals, and my schedule. We were winning.
>
> Then, the "Context Crash" happened.
>
> In a single session, Alfred, the assistant I'd spent dozens of hours "training", just... forgot. He lost the keys. He lost the memories. He lost the 10-year business history I'd fed him. I wasn't talking to my partner anymore; I was talking to a blank terminal.
>
> That's the moment I realized: Most people are setting up AI to fail.
>
> If you're relying on "chat history" as your memory, you're one token-limit away from a lobotomized assistant. I built this OpenClaw Survival Guide so you never have to experience that "Alfred Moment."
>
> Inside this guide, you'll learn the exact "Snapshot & Sync" system I use now to ensure your agent's memory is written in stone, not sand.

- **Design:** Story-telling layout with emphasis on emotional beats (use italics, bold for key phrases)

### Section 4: What's Inside (Feature Grid)
- **Layout:** 2x2 grid on desktop, stacked on mobile
- **Cards (glassmorphic style with icons):**

1. **The Hostinger Hack**
   - Icon: 🖥️ or server icon
   - Text: "Run your agent for $0.00/month"

2. **The Grok Blueprint**
   - Icon: ⚡ or lightning bolt
   - Text: "Set up your first agent in 10 minutes"

3. **Context Mastery**
   - Icon: 🧠 or brain icon
   - Text: "Never lose your agent's memory again"

4. **Automated Backups**
   - Icon: 💾 or shield icon
   - Text: "The 'Snapshot & Sync' system"

- **Design:** Each card has hover effect (scale + glow), icon at top, title, brief description

### Section 5: Social Proof
- **Layout:** Horizontal stat display with logos
- **Content:**
  - "Trusted by **16,000+** creators on Twitter/X" (with X logo)
  - "**5,000+** YouTube subscribers" (with YouTube logo)
- **Design:** Clean, credible layout with large numbers and social platform logos

### Section 6: Footer
- **Links:**
  - Main Website: `https://www.dbcrypt0.com`
  - Twitter: `https://x.com/DBCrypt0`
  - YouTube: `https://youtube.com/@DBCryptoCorner?sub_confirmation=1`
- **Copyright:** © 2026 DBCrypt0. All rights reserved.
- **Design:** Simple, dark footer with centered links

---

## Page 2: Thank You Page (`thank-you.html`)

### Section 1: Success Message
- **Header:** "Mission Accomplished. Your Guide is Inbound! 🚀"
- **Sub-headline:** "Check your inbox. The 'OpenClaw Survival Guide' has been dispatched."
- **Note:** "If you don't see it in 5 minutes, check your Junk/Spam folder and drag it to your Primary tab. You don't want to miss the context-saving tips inside."
- **Design:** Celebratory feel with rocket emoji, centered layout

### Section 2: While You Wait for the PDF...
- **Headline:** "While You Wait for the PDF..."
- **Content:** "Don't let your AI end up like Alfred. I've already done the hard work of failing, losing data, and rebuilding from scratch. If you haven't watched the full walkthrough of how I set up my OpenClaw environment for maximum performance and $0.00 'lobotomy' risk, watch it now:"
- **YouTube Embed:** Add a placeholder for YouTube video embed
  - Use responsive iframe (16:9 aspect ratio)
  - Placeholder text: "YouTube tutorial video will be embedded here"

### Section 3: The Essentials

**Card 1: Secure Your Infrastructure (20% Off)**
- **Text:** "To run a serious agent, you need a serious host. I run my entire setup on Hostinger VPS. It's the best price-to-performance ratio I've found."
- **CTA Button:** "Get 20% Off Hostinger Hosting"
- **Link:** `https://www.hostinger.com/cart?product=vps%3Avps_kvm_4&period=12&referral_type=cart_link&REFERRALCODE=VJADABOSTK1Y&referral_id=019c297f-adc4-72bc-bf80-51d3782d99b1`
- **Note:** "(Use the link above to support the channel and get the best deal on your VPS.)"

**Card 2: Join the Conversation**
- **Text:** "I'm posting daily updates on AI strategy, OpenClaw optimizations, and the pivot to 'Creator-Centric AI' on Twitter and YouTube. Let's connect:"
- **Links:**
  - "Follow on Twitter/X" → `https://x.com/DBCrypt0`
  - "Subscribe on YouTube" → `https://youtube.com/@DBCryptoCorner?sub_confirmation=1`

### Section 4: What's Next?
- **Content:** "Keep an eye on your email. Over the next few days, I'm going to send you a few 'Pro-Tips' that didn't make it into the guide, specifically around Automations and Custom Soul Settings to make your agent actually sound like you."
- **Sign-off:** "See you on the other side, — Dave (DBCrypt0)"
- **Design:** Personal, conversational tone with signature

### Footer
- Same as main landing page

---

## SEO & Performance Requirements

### Meta Tags (Both Pages)
```html
<title>OpenClaw Survival Guide - Free PDF for Non-Technical Creators | DBCrypt0</title>
<meta name="description" content="Get the free OpenClaw Survival Guide and learn how to master AI agents without losing your data. Trusted by 16,000+ creators.">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta property="og:title" content="OpenClaw Survival Guide - Free PDF">
<meta property="og:description" content="Master AI agents without the technical headaches. Free guide from DBCrypt0.">
<meta property="og:image" content="/public/openclaw-logo-text.png">
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:creator" content="@DBCrypt0">
```

### Performance Optimizations
- Use Tailwind CDN or inline critical CSS
- Lazy load images below the fold
- Optimize logo file sizes (convert to WebP if needed)
- Defer non-critical JavaScript
- Ensure fast mobile load times (<2s)

---

## Critical Requirements Checklist

- [ ] Mobile-first design (test on 375px iPhone viewport)
- [ ] Glassmorphism effects on cards and form container
- [ ] Smooth animations (fade-in, hover effects)
- [ ] HighLevel form placeholder with proper styling
- [ ] YouTube embed placeholder on thank-you page
- [ ] All links functional (Twitter, YouTube, Hostinger, main site)
- [ ] SEO meta tags on both pages
- [ ] Responsive at 320px, 768px, 1024px breakpoints
- [ ] Dark mode color palette with neon accents
- [ ] Both logos displayed appropriately
- [ ] Social proof section with Twitter/YouTube stats

---

## Deployment Notes

- This will be deployed to **Vercel** (I'll handle deployment)
- Domain: `openclaw.dbcrypt0.com`
- If you need to create a `vercel.json`, just include basic config
- Ensure all asset paths are relative or absolute from root

---

**Build this now. Deliver production-ready HTML/CSS code that I can deploy immediately to Vercel. Make it stunning, fast, and conversion-optimized.**
