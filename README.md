# Bukkar Cardless Access Console

**Bukkar Ltd — Free Live Tool**
Live URL: https://tools.bukkar.com/cardless-access-console

## Deployment Reference
1. Post Title: Your card is gone. Your SIM is gone. Your access is not.
2. Tool Name: Bukkar Cardless Access Console
3. GitHub Repo Name: bukkar-cardless-access-console
4. Netlify Project Name: bukkar-cardless-access-console
5. ZIP File: bukkar-cardless-access-console.zip
6. Live URL: https://tools.bukkar.com/cardless-access-console
7. _redirects line (append to BukkarLtd/bukkar-tools repo):
   /cardless-access-console    https://bukkar-cardless-access-console.netlify.app    200!

## Approval Gate
- Audience: Travellers & globally mobile professionals locked out of cards, SIM, or device
- Pain class: D. Device/SIM/App-Dependency Pain
- Pillar: Borderless Access

## Architecture
- Live Claude-powered execution agent (claude-sonnet-4-6)
- Own-key tier: user pastes their Claude API key, stored only in browser localStorage, tool calls api.anthropic.com directly — zero cost to Bukkar
- Subscription tier: built, inactive (no live Stripe)
- One-time tier: built, inactive (no live Stripe)

## Deploy Steps
1. Create GitHub repo `bukkar-cardless-access-console` under BukkarLtd organisation
2. Push all files to repo root
3. Netlify Pro (VentureOSAI account): New site → Connect to GitHub → publish dir `.` → deploy
4. Rename Netlify project to `bukkar-cardless-access-console`
5. Append to BukkarLtd/bukkar-tools `_redirects`:
   /cardless-access-console    https://bukkar-cardless-access-console.netlify.app    200!
6. Commit → auto-redeploy → verify at https://tools.bukkar.com/cardless-access-console

---
Powered by VentureOS AI · Built by Sceamdo · ventureosai.com
Mohammad Bukkar | Economic Systems Architect and Founder — Sceamdo · VentureOS AI · Bukkar Ltd
