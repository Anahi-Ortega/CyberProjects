# Gone Phishing

## Brief

Open the Wareville inbox linked at the top of this task. You will work through a series of messages, each one appearing as it did for the people who left town.

Then make the call: real or phishing?

### Goals

Clear the passing threshold, and the inbox will present your flag on screen.

### Clues Provided

Verify the source, verify the destination, and then verify the request. If anything fails these checks, do not click.

The TBFC domain is `wareville.thm`.

## Walkthrough

We open the website and are presented with a welcome message and the challenge objectives.

![Site Opening](../images/AoC-03/wareville-security-site.png)

As we review the emails, we need to keep an eye out for five common phishing indicators:

1. Real sender versus display name.
2. Lookalike domains.
3. Masked links.
4. Urgency and pressure.
5. Generic greetings.

I reviewed several emails, each containing at least one of these red flags.

![Example 01](../images/AoC-03/02.png)

![Example 02](../images/AoC-03/03.png)

---

The next email appeared to come from a valid domain and contained no sense of urgency. Furthermore, the link within the email directed us to a resource hosted under the `thm` domain.

![Example 03](../images/AoC-03/04.png)

Our assessment was correct, and the resulting summary confirmed the indicators we had identified.

![Example 04](../images/AoC-03/05.png)

---

![Example 05](../images/AoC-03/06.png)

The context of this email includes a suspicious request accompanied by instructions not to share the information with anyone. This violates the second-channel verification principle, which encourages independently verifying unusual requests through another communication channel.

![Example 06](../images/AoC-03/07.png)

---

![Final Email](../images/AoC-03/final-email.png)

The final email was the phishing message sent to everyone in Wareville. It contained several red flags:

- **Lookalike domain:** `townhall@warevile.thm` quietly drops a letter from `wareville`. At a glance, it resembles the legitimate domain, but it is actually different.
- **Unusual offer:** "Wareville is giving you the entire December off, fully paid!" is not the type of announcement employees should blindly trust when it arrives unexpectedly through email. An announcement like this should be independently verified through a manager or Townhall.
- **Urgency and pressure:** "Please click the link below before this Friday" creates a false sense of urgency. Even when an offer sounds appealing, deadlines should not prevent us from verifying its legitimacy.
- **Suspicious destination:** The button says "Confirm My Holiday" but points to `tbfc-holiday-2026.thm`, a domain TBFC has never used. Hovering over the link before clicking reveals the mismatch.

---

![Final Explanation](../images/AoC-03/final.png)

After correctly identifying 100% of the emails, we are presented with the challenge flag:

`THM{wareville_mcskidy_last_line_of_defense}`

## Lessons Learned

This room challenged me to slow down and evaluate multiple email elements carefully rather than making assumptions based on appearances.

In a time when we are encouraged to respond quickly and minimize the time spent on routine tasks, it is easy to overlook suspicious details. Phishing attacks often exploit this behavior by creating urgency, using familiar names, or presenting requests that appear legitimate.

The exercise reinforced the importance of examining sender addresses, verifying destination URLs, identifying suspicious requests, and using a second communication channel when something seems unusual.

Ultimately, recognizing phishing attempts requires more than simply identifying suspicious links. It requires evaluating the entire context of a message before deciding whether it can be trusted.