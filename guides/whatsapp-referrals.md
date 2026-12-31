# Get referrals with one WhatsApp message

Happy customers rarely talk about you unless they have a reason and a moment to do it. This guide gives them both.

I built this process with a dental practice in Italy that I have followed since 2020. Each patient gets a voucher for a friend with the invoice. A WhatsApp message reminds them before it expires.

| Result at that practice | |
|---|---|
| New patients a month from referrals, before the reminder | 1 or 2 |
| After the reminder | at least 27 |
| Cost per new patient, referrals | €70 |
| Cost per new patient, Facebook ads | €92 |

This is one business. Your numbers depend on where you start.

**You need:** a CRM, WhatsApp Business API and the [message template](../templates/whatsapp-referral.md).

## 1. Choose the gift for the friend

Start from the offer. At the practice it is a dental cleaning at half price, valid for one month. To choose yours, answer three questions:

- **What costs you little and is worth a lot to them?** Think of a first session, a trial or a check-up.
- **What leads to a second purchase?** The cleaning leads to a visit, and the visit to a treatment plan.
- **When does it expire?** One month is enough time without letting people forget.

## 2. Send one reminder, 15 days later

The voucher goes out with the invoice, on the day of the service. The good experience is still fresh.

```mermaid
flowchart LR
  A[Service done] --> B[Voucher with the invoice, same day]
  B --> C[The CRM waits 15 days]
  C --> D[WhatsApp reminder, only with consent]
  D --> E[The friend books]
  E --> F[The CRM records the source and who sent them]
```

In 2023 the practice used both email and WhatsApp for confirmations and reminders. We kept only WhatsApp, because more people acted on it.

## 3. Write it like a person

Keep the message short, sign it with a real name and ask for one thing. The customer must be able to forward it without changes. Copy the [template](../templates/whatsapp-referral.md), or use this prompt:

```
Write a WhatsApp message for my customers.

Business: [sector and city]
Who signs it: [name and role]
Offer for the friend: [gift, discount, expiry date]
Where they find the voucher: [invoice, receipt, confirmation email]
Tone: [formal or informal], warm, plain, as I would write it by hand

Rules: 400 characters at most, no emoji, no exclamation marks, one request at the end. The customer must be able to forward the message without changes.

Give me 3 versions. Tell me which one Meta is most likely to approve as a WhatsApp template, and why.
```

**Consent comes first.** Meta must approve the template, and the customer must have agreed to receive offers. Ask when they book, save the answer in the CRM and send only to those who said yes. In health care, never mention the treatment in the message. Check the rules of your country and your profession too.

## 4. Connect the CRM to WhatsApp

If your CRM connects to WhatsApp Business, use that. If it does not, you can use a chain like the one at the practice:

1. The CRM records the invoice. After 15 days, an automatic rule sends an email to a dedicated inbox.
2. Zapier reads that email and takes the name and phone number.
3. The data goes into a row of a Google Sheet.
4. Integrately sees the new row and sends the approved WhatsApp template.
5. Replies arrive in Gmail, where the front desk answers them.

Each step you remove is one less thing that can break. Each service also handles personal data, so list them all in your privacy notice.

## 5. Record where each customer comes from

When someone books with a voucher, fill in two CRM fields: **source = referral** and **who sent them**.

At the end of the month, look at three numbers:

- vouchers used
- first appointments
- revenue by source

Then write a thank-you by hand to whoever sent you a friend.

## Final check

- [ ] The offer has a clear expiry date.
- [ ] The customer gets the voucher on the day of the service.
- [ ] The reminder goes out once, before the voucher expires.
- [ ] Only customers who gave consent receive it.
- [ ] Meta approved the template, and a real person signs it.
- [ ] The CRM shows the source of each new customer and who sent them.

Write down how many referrals you get in a month today. Compare that number after the first two months.

**Previous guide:** [Choose a CRM in 10 minutes](choose-a-crm.md)
