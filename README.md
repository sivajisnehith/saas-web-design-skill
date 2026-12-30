# saas-web-design

A skill for Codex (and Claude Code) that helps it design SaaS marketing sites, landing pages and pricing pages that don't look AI-generated.

It gives the agent concrete rules for typography, colour, layout, responsive design, motion and copy, plus a screenshot review loop. The values are calibrated against Linear, Vercel, Stripe, Attio and Resend.

## Install in Codex

You need Git and access to this repo. The folder must be named `saas-web-design`.

**macOS / Linux**

```bash
git clone https://github.com/sivajisnehith/saas-web-design-skill.git ~/.agents/skills/saas-web-design
```

**Windows (PowerShell)**

```powershell
git clone https://github.com/sivajisnehith/saas-web-design-skill.git "$HOME\.agents\skills\saas-web-design"
```

To use it in one project only, clone it into `.agents/skills/saas-web-design` inside that project instead.

Run `/skills` in Codex to check that `saas-web-design` is listed. If it isn't, restart Codex.

## Use it

Type `$saas-web-design` in your prompt, followed by what you want:

```text
$saas-web-design Build a landing page for my invoicing app for freelancers. Use Next.js and Tailwind.
```

```text
$saas-web-design Review my homepage. List what makes it look AI-generated, then fix it.
```

```text
$saas-web-design Redesign the pricing page. Keep the copy and make it work well on mobile.
```

Codex can also pick the skill up by itself when you ask for a marketing page, but naming it is more reliable.

### Tips

- Say who the product is for, what it does and which framework you use.
- Give it real product screenshots if you have them. The skill builds the page around the product.
- The review loop takes browser screenshots, so let Codex use Playwright if it asks.
- It is meant for marketing pages, not dashboards or logged-in app screens.

## Update

```bash
git -C ~/.agents/skills/saas-web-design pull
```

## Install in Claude Code

Clone it into `~/.claude/skills/saas-web-design`, then type `/saas-web-design`.

## What's inside

- `SKILL.md`: the rules the agent follows
- `references/measurements.md`: values measured from the live sites in December 2026
- `references/screens/`: homepage screenshots for visual comparison

The screenshots and brand names belong to their owners and are included for reference only. This project is not affiliated with them.
