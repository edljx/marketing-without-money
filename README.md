[![License: CC0-1.0](https://img.shields.io/badge/License-CC0%201.0-lightgrey.svg)](http://creativecommons.org/publicdomain/zero/1.0/)
[![Contributions Welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg)](CONTRIBUTING.md)

<div align="center">
  <img src="assets/edljxtp.PNG" alt="edljx logo" width="200" />
  <h1>Marketing Without Money</h1>
  <p><strong>Ditch the subscription, keep the productivity.</strong></p>
</div>

### About edljx
We are a friendly, scrappy tech hub dedicated to helping curious builders replace expensive subscriptions with practical, affordable alternatives. We believe technology should empower, not bankrupt. Whether you're a student, indie creator, or just a tinkerer, we're here to share honest guides and real-world tools that respect your wallet.

🌐 **Website:** [edljx.com](https://edljx.com)  
📧 **Community:** [members.edljx.com](https://members.edljx.com)

---

### 📖 360° Overview
**Why is this helpful?**  
This repository serves as a centralized knowledge base for this topic. Instead of scattered bookmarks, we provide a curated, maintained directory.

**Who is this for?**  
Learners and professionals seeking verified, high-quality resources.

### 🌍 Impact on the Everyday Person & Tech Enthusiast
**For the Everyday Person:**  
This isn't just "computer code"; it's about autonomy. By understanding and using these tools, you stop being a passive consumer who pays monthly rent for digital life. You become an owner. It means keeping your family photos safe without paying Apple/Google, working from anywhere without restriction, or learning a skill that can double your income.

**For the Tech Enthusiast:**  
This is your playground. These resources remove the guardrails found in commercial software. You get to see "how the sausage is made," tweak every config file, and build systems that are faster, more private, and uniquely yours. It's the difference between driving an automatic sedan and tuning a manual racecar.

**How to use this safely:**  
We verify links, but the internet changes. Always check the credibility of 3rd party resources before downloading files.

### ✨ Specific Benefits to Your Life
Saves you dozens of hours of research. We cut through the noise to find the signal.

### 📚 Additional Reading
- *No specific reading linked yet. Check the main list above.*

---


---

# Marketing Without Money

**Free marketing strategies** for bootstrapped startups, indie hackers, and small businesses. Focus on FOSS and self-hosted tools.

[![License: CC0-1.0](https://img.shields.io/badge/License-CC0%201.0-lightgrey.svg)](http://creativecommons.org/publicdomain/zero/1.0/)
[![Contributions Welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg)](CONTRIBUTING.md)

---

## 📋 Table of Contents

- [Content Marketing](#content-marketing)
- [Email Marketing](#email-marketing)
- [Social Media](#social-media)
- [SEO](#seo)
- [Community Building](#community-building)
- [Public Relations](#public-relations)
- [Product Hunt & Launches](#product-hunt--launches)
- [Partnerships & Collaborations](#partnerships--collaborations)
- [Referral Programs](#referral-programs)
- [Analytics & Tracking](#analytics--tracking)
- [FOSS Marketing Stack](#foss-marketing-stack)

---

## Content Marketing

### Blogging

#### Why Blog?
- Builds SEO long-term
- Establishes expertise
- Generates leads
- Costs nothing but time

#### Free Blogging Platforms

| Platform | Pros | Cons |
|----------|------|------|
| **Dev.to** ⭐ | Developer audience, built-in readers | Tech-focused only |
| **Hashnode** | Custom domain free, SEO | Smaller audience |
| **Medium** | Large audience | Algorithm-dependent |
| **Substack** | Email built-in | Sharing revenue |
| **GitHub Pages** 🆓 | Full control, free hosting | Technical setup |

#### Self-Hosted Blogging (FOSS) 🆓

| Platform | Best For | Link |
|----------|----------|------|
| **Ghost** ⭐ | Professional blogs | https://ghost.org/ |
| **WordPress** | Flexibility | https://wordpress.org/ |
| **Hugo** ⭐ | Speed, developers | https://gohugo.io/ |
| **Jekyll** | GitHub integration | https://jekyllrb.com/ |
| **11ty** | Performance | https://www.11ty.dev/ |

### Content Ideas That Work

1. **How-to guides** - Solve specific problems
2. **Comparisons** - "X vs Y" posts
3. **Case studies** - Show real results
4. **Behind the scenes** - Build journey content
5. **Tools/resources lists** - Like this repo!

---

## Email Marketing

### Self-Hosted Email (FOSS) 🆓

#### Listmonk ⭐

- Self-hosted newsletter manager
- High performance (100K+ subscribers)
- Free forever
- **Website:** https://listmonk.app/
- **License:** AGPL v3

```yaml
# Docker Compose for Listmonk
version: "3.7"
services:
  listmonk:
    image: listmonk/listmonk:latest
    ports:
      - "9000:9000"
    environment:
      - TZ=UTC
```

#### Mailtrain 🆓

- Self-hosted email marketing
- GDPR compliant
- **Website:** https://mailtrain.org/
- **License:** GPL v3

#### Mautic 🆓

- Full marketing automation
- Self-hosted
- Lead scoring, workflows
- **Website:** https://www.mautic.org/
- **License:** GPL v3

### Free Email Sending

| Service | Free Tier | Notes |
|---------|-----------|-------|
| **Mailgun** | 5,000/mo (3 months) | Developer-friendly |
| **SendGrid** | 100/day | Twilio owned |
| **Amazon SES** | ~$0.10/1000 | Very cheap |
| **Brevo (Sendinblue)** | 300/day | Full features |
| **Mailjet** | 6,000/month | EU-based |

### Email List Building

1. **Lead magnets** - Free ebooks, templates, tools
2. **Exit intent popups** - Last chance capture
3. **Content upgrades** - Bonus content for subscribers
4. **Waitlists** - Pre-launch lists
5. **Newsletter referral programs**

### Email Best Practices

- **Subject lines:** 40-60 characters
- **Personalization:** Use names
- **Single CTA:** One action per email
- **Mobile-first:** 50%+ open on mobile
- **Unsubscribe:** Make it easy (legally required)

---

## Social Media

### Platform Strategy

| Platform | Best For | Content Type |
|----------|----------|--------------|
| **Twitter/X** ⭐ | Tech, B2B, indie hackers | Threads, hot takes |
| **LinkedIn** | B2B, professional | Long-form, case studies |
| **Reddit** | Communities, research | Helpful answers |
| **TikTok** | B2C, younger audience | Short video |
| **YouTube** | Tutorials, demos | Long-form video |
| **Instagram** | Visual products, lifestyle | Images, reels |

### Build in Public

**What to share:**
- Revenue numbers (MRR updates)
- User growth milestones
- Feature releases
- Challenges and failures
- Lessons learned

**Where to do it:**
- Twitter/X (#buildinpublic)
- Indie Hackers
- Your blog

### FOSS Social Media Tools 🆓

#### Scheduling

| Tool | Type | Notes |
|------|------|-------|
| **Buffer** | Freemium | 3 channels free |
| **Sofia** | Freemium | 4 posts per network per month, with WhatsApp photo intake |
| **Typefully** | Freemium | Twitter-focused |
| **Mastodon** 🆓 | Self-hosted social | Alternative to Twitter |

#### Analytics

| Tool | Type | Link |
|------|------|------|
| **Plausible** 🆓 | Self-hosted | Social referrals |
| **Umami** 🆓 | Self-hosted | Traffic sources |

### Engagement Tactics

1. **Reply to relevant posts** - Add value, not promos
2. **Join conversations** - Don't just broadcast
3. **DM networking** - Personal connections
4. **Comment on influencer posts** - Visibility
5. **Share others' content** - Build relationships

---

## SEO

### Free SEO Tools

| Tool | Use | Link |
|------|-----|------|
| **Google Search Console** ⭐ | Performance data | https://search.google.com/search-console |
| **Google Trends** | Keyword research | https://trends.google.com/ |
| **Ubersuggest** (free tier) | Keyword ideas | https://neilpatel.com/ubersuggest/ |
| **AnswerThePublic** (limited) | Question research | https://answerthepublic.com/ |
| **Ahrefs Webmaster Tools** ⭐ | Backlinks | https://ahrefs.com/webmaster-tools |

### SEO Checklist

#### Technical SEO
- [ ] Fast loading (<3s)
- [ ] Mobile-friendly
- [ ] HTTPS enabled
- [ ] Sitemap submitted
- [ ] robots.txt configured

#### On-Page SEO
- [ ] Title tags (50-60 chars)
- [ ] Meta descriptions (150-160 chars)
- [ ] Header hierarchy (H1, H2, H3)
- [ ] Internal linking
- [ ] Image alt tags

#### Content SEO
- [ ] Long-form content (1500+ words)
- [ ] Target keywords naturally
- [ ] Answer search intent
- [ ] Update old content
- [ ] Add schema markup

### Link Building (Free)

1. **Guest posting** - Write for others
2. **HARO** - Help A Reporter Out
3. **Podcast appearances** - Free backlinks
4. **Resource page outreach** - "Add to your list"
5. **Broken link building** - Find dead links, suggest yours
6. **Directory listings** - Relevant directories

---

## Community Building

### Where to Build Community

| Platform | Type | Cost |
|----------|------|------|
| **Discord** | Real-time chat | Free |
| **Slack** | Professional chat | Free tier |
| **Circle** | Forums + chat | $39/mo |
| **Discourse** 🆓 | Forums | Self-hosted free |
| **GitHub Discussions** | Open source projects | Free |

### Self-Hosted Community (FOSS) 🆓

#### Discourse ⭐

- Modern forum software
- Self-hosted
- Used by major companies
- **Website:** https://www.discourse.org/
- **License:** GPL v2

#### Flarum 🆓

- Modern, fast forums
- Lightweight
- **Website:** https://flarum.org/
- **License:** MIT

#### Matrix/Element 🆓

- Decentralized chat
- Self-hosted
- **Website:** https://element.io/
- **License:** Apache 2.0

### Community Tactics

1. **Be genuinely helpful** - No ulterior motives at first
2. **Create value before extracting** - 10 gives before 1 ask
3. **Highlight community members** - Make others look good
4. **Consistent presence** - Show up regularly
5. **Exclusive content** - Reward community members

---

## Public Relations

### Free Press Coverage

#### Write Effective Pitches

```markdown
Subject: [Story angle] - [Your company]

Hi [Name],

I noticed you cover [topic]. I wanted to share something 
that might interest you:

[One paragraph: What's the story? Why now? Why care?]

[One paragraph: Proof/traction/credibility]

Happy to share more details or arrange an interview.

Best,
[Name]
```

#### Where to Get Coverage

| Type | Examples |
|------|----------|
| **Tech news** | TechCrunch, The Verge, Ars Technica |
| **Startup blogs** | Indie Hackers, Hacker News, StartupStash |
| **Industry blogs** | Niche publications in your space |
| **Podcasts** | Indie Hackers, How I Built This |
| **Newsletters** | TLDR, Morning Brew, Hacker Newsletter |

#### HARO (Help A Reporter Out)

- Free journalist queries
- 3x daily emails
- Respond fast (same day)
- **Website:** https://www.helpareporter.com/

### Press Kit

Include:
- Company description (short/long)
- Founder bios
- Logos (PNG, SVG, various sizes)
- Product screenshots
- Press mentions
- Contact information

---

## Product Hunt & Launches

### Product Hunt Playbook

#### Before Launch
1. **Build followers early** - Be active on PH
2. **Get a hunter** - Consider influential hunter
3. **Prepare assets** - GIF, images, tagline
4. **Line up supporters** - Don't ask for upvotes (against rules)
5. **Choose Tuesday-Thursday** - Most active days

#### Launch Day
1. **Launch at midnight PST** - Full 24 hours
2. **Engage all day** - Answer every comment
3. **Share on social** - Your channels
4. **Email your list** - Ask for feedback (not upvotes)

#### What to Prepare

| Asset | Specs |
|-------|-------|
| **Tagline** | 60 characters max |
| **Description** | 260 characters |
| **Gallery** | 5-8 images/GIFs |
| **Logo** | 240x240px |
| **Video** | Optional but helps |

### Other Launch Platforms

- **Hacker News (Show HN)** - Tech-focused
- **Indie Hackers** - Bootstrapped products
- **BetaList** - Pre-launch products
- **Launching.io** - Launch tracking
- **Reddit** - Relevant subreddits

---

## Partnerships & Collaborations

### Types of Free Partnerships

1. **Integration partnerships** - Build integrations
2. **Content collaborations** - Guest posts/podcasts
3. **Co-marketing** - Joint webinars/content
4. **Affiliate relationships** - Mutual referrals
5. **Bundle deals** - AppSumo-style bundles

### How to Approach Partners

```markdown
Subject: Partnership idea - [Your Company] x [Their Company]

Hi [Name],

I love what you're building with [Their Product]. I run 
[Your Product] and think our audiences overlap nicely.

Idea: [Specific, mutually beneficial partnership]

Benefit for you: [What they get]
Benefit for us: [What you get]

Would you be open to a quick call to explore?

Best,
[Name]
```

---

## Referral Programs

### Self-Hosted Referral (FOSS) 🆓

#### Rewardful Alternative: Build Your Own

- Track referral codes in your database
- Generate unique links per user
- Credit accounts on conversion

### Free/Cheap Referral Tools

| Tool | Free Tier | Notes |
|------|-----------|-------|
| **Viral Loops** | 1000 participants | Good templates |
| **ReferralCandy** | 30-day trial | E-commerce |
| **SparkLoop** | Free tier | Newsletter focus |

### Referral Program Tips

1. **Make it easy** - One-click sharing
2. **Reward both sides** - Referrer AND referee
3. **Clear value** - "$20 credit" not "points"
4. **Remind users** - In-app and email
5. **Celebrate referrers** - Leaderboards, shoutouts

---

## Analytics & Tracking

### Self-Hosted Analytics (FOSS) 🆓

#### Plausible ⭐

- Privacy-friendly
- Simple dashboard
- Fast, lightweight
- **Website:** https://plausible.io/
- **License:** AGPL v3

```yaml
# Docker Compose for Plausible
version: "3"
services:
  plausible:
    image: plausible/analytics:latest
    ports:
      - 8000:8000
```

#### Umami ⭐

- Privacy-focused
- Self-hosted
- Beautiful UI
- **Website:** https://umami.is/
- **License:** MIT

#### Matomo 🆓

- Google Analytics alternative
- Full featured
- Self-hosted
- **Website:** https://matomo.org/
- **License:** GPL v3

### Free Analytics

| Tool | Use | Link |
|------|-----|------|
| **Google Analytics 4** | Full analytics | https://analytics.google.com/ |
| **Cloudflare Analytics** | Traffic overview | https://cloudflare.com/ |
| **Simple Analytics** | Privacy-first | https://simpleanalytics.com/ |

### What to Track

1. **Traffic sources** - Where visitors come from
2. **Top pages** - What content works
3. **Conversion rate** - Visitors to signups
4. **Retention** - Return visitors
5. **Referrals** - What drives word-of-mouth

---

## FOSS Marketing Stack

### Complete Free Stack 🆓

| Need | FOSS Solution |
|------|---------------|
| **Website** | Hugo / Jekyll / Ghost |
| **Blog** | Ghost / WordPress |
| **Email** | Listmonk + Amazon SES |
| **Newsletter** | Listmonk |
| **Analytics** | Plausible / Umami |
| **Community** | Discourse / Matrix |
| **Social** | Mastodon (own instance) |
| **Forms** | Formbricks |
| **CRM** | Monica / Twenty |
| **Automation** | n8n |

### Cost Analysis

| Approach | Monthly Cost |
|----------|--------------|
| **Traditional SaaS** | $200-500+ |
| **Self-hosted FOSS** | $5-20 (VPS only) |

---

## Quick Wins Checklist

### Week 1
- [ ] Set up Google Search Console
- [ ] Claim social media handles
- [ ] Create 1 long-form blog post
- [ ] Post on Twitter/X daily

### Week 2
- [ ] Set up email capture
- [ ] Guest post pitch to 5 sites
- [ ] Join 3 relevant communities
- [ ] Start building in public

### Week 3
- [ ] Launch on Product Hunt (or BetaList)
- [ ] HARO responses (3x daily)
- [ ] First newsletter issue
- [ ] Podcast pitch to 3 shows

### Ongoing
- [ ] 1 blog post per week
- [ ] Daily social engagement
- [ ] Weekly newsletter
- [ ] Monthly guest post

---

## Contributing

Contributions welcome! See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](http://creativecommons.org/publicdomain/zero/1.0/)
