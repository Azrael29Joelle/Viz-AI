# Marketing plan video: script

**No Alert Left Unanswered** · 8 slides · about 6 minutes

Everyone has the same amount to say: about 180 words, roughly a minute and a half. The same text is in the speaker notes. Say it in your own words; don't read it.

| Speaker | Slides | What you present | Based on your work | Words |
|---|---|---|---|---|
| Joelle | 1, 2, 8 | Opening, problem and solution, Susan, closing | Team leader; strategy and Lean Canvas (#42, #47) | 182 |
| Cleopatra | 3, 7 | Customers, market, business model and price | Customers, segments, business model, marketing mix (#44) | 191 |
| Doaa | 4, 6 | Competitors, BCG, crossing the chasm | Competitors, life cycle, BCG, chasm (#45) | 178 |
| Hiba | 5, 7 | SWOT and PEST, safe installation in the hospital | PESTLE social and environmental (#38), architecture decisions (#46) | 177 |

## Slide 1: Title (Joelle)

Hi, we're Joelle, Hiba, Doaa and Cleopatra, and this is No Alert Left Unanswered. Last time we showed you the technology. Today: who will buy it, and why from us.

## Slide 2: Problem and solution (Joelle)

Remember Susan? She is our fictional patient. Her stroke alert was sent at 9:20 and answered at 10:10. Fifty minutes.

So the problem, in one sentence: when the on-call doctor misses a stroke alert, someone has to notice, and chase the next doctor by hand. Susan is fictional, but one American hospital described exactly this.

The solution, in one sentence: our add-on passes every unanswered alert to the next doctor, using rules the hospital has already tested in a simulation.

Cleopatra, who needs this first?

## Slide 3: The market (Cleopatra)

We start with Israel's eleven thrombectomy centers, the hospitals that can remove the clot. According to the State Comptroller, six of them depend on one specialist. They are our first customers. Through them we reach the hospitals that send them patients.

At our price, Israel is worth about 165 thousand euros a year. The United States could reach 30 million at most.

We haven't run our own survey yet, so we started with a published one, from surgical teams in one American hospital. When the doctor didn't respond, 61 percent of nurses felt uncomfortable going to the attending. But 95 percent of attendings wanted that call. Next, we ask stroke teams. Doaa, who are our competitors?

## Slide 4: Competitors (Doaa)

We compared four companies, using public information. Viz.ai finds the stroke and alerts the team. TigerConnect, Spok and PerfectServe already escalate when nobody answers. So, to be honest, escalation by itself is not our advantage.

Look at the last row. We found no company that lets a hospital simulate its own escalation rules before switching them on. A question mark means we found nothing public. It is not proof.

That is our position: test first, then go live. Hiba, what helps us, and what stands in our way?

## Slide 5: SWOT and PEST (Hiba)

Our strength is that hospitals can test before they commit, and keep the system they already have. Our weakness: we have no partner hospital yet, and no clinical or regulatory expert.

The opportunity is that specialists are few, and staff are tired of alarms. The threats are strong competitors and medical-device approval.

PEST explains why. Politically, Israel supports digital health. Economically, budgets are tight, so we must prove our value. Socially, every extra message adds to the load, so we count messages too. Technologically, alert tools exist, so we connect to them. Doaa, what is our strategy?

## Slide 6: Our strategy (Doaa)

In the BCG matrix we are a Question Mark: the market is growing fast, and our share is zero. To become a Star, we must win one narrow niche.

The hard part is the chasm. A large academic center may be happy to try something new. The early majority wants proof from a hospital like their own.

So we start with stroke alerts only. We include a smaller hospital in the pilot. And we begin with a simulation that never touches the live system. Cleopatra, how do we make money?

## Slide 7: Marketing mix and business model (Cleopatra)

The hospital pays, the stroke team uses it, and the patient benefits. We sell directly to the centers, and show a demo on made-up alerts.

We propose 15 thousand euros a year, plus 5 thousand for setup. A Dutch study values each minute of faster treatment at 309 euros of health. So saving 49 minutes a year covers the subscription. That is value of care, not hospital profit. Hiba, how does it go live safely?

## Slide 7: Marketing mix and business model (Hiba)

In four steps. We map who is on call. We simulate the rules. We run silently, without sending real alerts. Only then, with the hospital's approval, we go live.

The same rules engine runs in the simulation and in real life, so the test reflects the real product. We also store only times and roles, with no scans and no patient names. And the hospital gets a dashboard and a report that show exactly what changed. Joelle, back to Susan.

## Slide 8: References and closing (Joelle)

With our rules, Susan's alert doesn't wait for someone to notice. It moves on. We can't promise she is treated 40 minutes sooner. We can promise that nobody has to guess whether her alert was answered.

Our goal is three paying hospitals by the end of year three. We are looking for the first one to run a simulation with us.

No alert left unanswered. Thank you.

## If you are asked

**Doesn't Viz.ai already do this?** We found no public documentation that it passes an unanswered alert on after a set time. Its website does quote a customer about "requiring responses within the app", so we need to ask the company directly.

**Viz.ai alerts the whole team at once. So who is left to escalate to?** True, it alerts the whole on-call team. But an alert to everyone can still end with nobody taking responsibility. We track who accepted it, and act if no one did. How often that happens is exactly what our survey must measure.

**Is an unanswered alert really a problem?** One US hospital with 772 beds described it: no backup if the neurologist didn't call back. After it automated the calls, the average response went from 22 to 2 minutes [46]. This is a vendor's case study of one hospital, so our survey needs to check it here.

**Then why not just buy PerfectServe?** Its escalation is proven. What we didn't find is a way to test your own rules before switching them on. We could also connect to systems like it.

**What did your survey find?** We have not run our own yet. The questionnaire and interview guide are ready, and we need hospital staff to agree to take part. The numbers on slide 3 come from a published survey of surgical staff in one US hospital [58]. They show that people hesitate to escalate, but they are not about stroke teams.

**Where does 49 minutes come from?** €15,000 divided by €309 per minute is about 49. The €309 is the value of better health in a Dutch model [8], not money the hospital receives. Setup cost is not included; with it, the first year needs about 65 minutes.

**If a center has only one specialist, who is the "next doctor"?** That is a real limit. The hospital chooses the next step, and it may be a specialist at another center. It is one reason we include a referring hospital in the pilot.

## Recording checklist

- [ ] Keep the camera window in the bottom-right corner. It is empty on slides 3 to 7
- [ ] Say the numbers exactly as they appear on the slide
- [ ] Slide 3: say clearly that the survey is published, not ours
- [ ] Compress the video to under 250 MB (the first one was 22 MB after compression)
- [ ] Upload it, set the link so that anyone with it can view, and test it in a private browser window