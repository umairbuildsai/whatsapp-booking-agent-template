# WhatsApp Booking Agent Template

A free starter template for a WhatsApp AI agent that replies to customers in seconds, answers service/price questions, books appointments in available times and logs every enquiry.

> Template only. Connect your own WhatsApp provider, calendar and sheet/CRM using official docs. No credentials included. Follow WhatsApp/platform messaging rules and only message people who contacted you or gave consent.

## What it does

1. Greets the customer and asks what they need.
2. Answers from your FAQ only. No invented prices or promises.
3. Checks available times, with days off, breaks and booked hours blocked.
4. Books only free slots. No double booking.
5. Confirms name, service, date and time in the chat.
6. Saves the booking to your sheet and notifies you.
7. Sends a reminder before the appointment.

## Files

- `system-prompt.md` — agent prompt, replace every `[BRACKET]`.
- `conversation-flow.md` — booking, reschedule, cancel and human-handover paths.
- `booking-sheet-columns.csv` — sheet columns.
- `message-templates.md` — confirmation, reminder and missed-enquiry messages.

## Test before live

Test: new booking, price question, fully booked day, reschedule, cancel, customer asks for human, unclear message, and a service you do not offer.

Built by Umair Builds AI — https://umairbuildsai.github.io/
