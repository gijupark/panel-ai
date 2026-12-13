# Panel AI: synthetic customer research for builders

**Live:** [panel-ai.com](https://panel-ai.com) · **Role:** Founder / Product Manager · **Status:** Live, preparing an App Store launch

> This repo is a product case study. The app's source code is kept private.

## The problem

Solo founders and small teams ship without talking to enough customers. Real interviews are slow,
and early feedback from friends is too polite. Builders need a fast, honest first read on whether
the problem is urgent and whether anyone would pay, *before* they spend weeks on outreach.

## Who it's for

Founders, solo builders, designers and small agencies validating an idea, its positioning or its pricing.

## What it does

```text
 ZIP your project ──> AI summary ("here's what I understood") ──> you confirm
        │
        v
 50–100 simulated personas score 7 aspects ──> each decides: would I pay?
        │
        v
 Report: panel score · segments · pricing signal · kill risks · next experiments
```

The seven aspects: problem urgency, solution fit, time to value, value for money,
trust and credibility, switching cost, and edge over alternatives.

## Key product decisions

| Decision | Why |
|---|---|
| **Confirm the AI's summary before the panel runs** | If the AI misread the project, every score after that is wrong. One cheap check up front protects the whole report. |
| **Personas must name the claim they believe least** | Users' own materials are biased in their favor. Forcing skepticism keeps the panel from becoming a flattery machine. |
| **"Tough-crowd mode"** | Some users want a harder bar before showing investors. It's a setting, not a separate product. |
| **Export every critique to .xlsx / Google Sheets** | The target user is analytical. Raw data builds more trust than a summary alone. |
| **Skip secret-looking files in the ZIP, unread** | Builders upload real code. Never reading credentials removes a major adoption blocker. |
| **Positioned as a step before real interviews** | The page says plainly that personas are simulated. It sharpens your questions; it doesn't replace customers. |

## Pricing and packaging

| Plan | Price | Panels / month | Persona chats |
|---|---|---|---|
| Free | $0 | 1 (+5 with your own AI via API/MCP) | 30 |
| Starter | $19/mo | 5 (+25 with your own AI) | 400 |
| Pro | $49/mo | 20 (+100 with your own AI) | 2,000 |

**Why "bring your own AI":** model cost is the main variable cost. Letting power users run panels
on their own AI keys expands usage without growing my costs, and keeps the free tier generous.

## What I'd measure next

- **Activation:** % of sign-ups who finish their first panel
- **Aha moment:** % who open the report and export the spreadsheet
- **Free → paid conversion**, and which plan limit triggers the upgrade
- **Calibration:** whether panel "would pay" verdicts line up with real customer interviews

## Roadmap

- [x] Web app live at panel-ai.com
- [ ] iOS App Store launch
- [ ] Calibration study: compare panel verdicts with real interviews for 5 projects
