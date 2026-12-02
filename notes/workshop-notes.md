# BookIt discovery workshop: raw notes

<!--
This material is provided for illustrative and educational purposes only.
It is supplied "as is", without warranty of any kind, express or implied,
including warranties of merchantability, fitness for a particular purpose or non-infringement.
-->

*Sample data for the starter kit. Fictional and anonymised. Roles only, no names.*

Attendees: Product owner, Customer service manager, Operations lead, Legal adviser, Branch manager (North region), Accessibility lead, Developer (lead).

---

**Product owner**
- Customers keep phoning to move appointments. Can they do it themselves? That's the big one.
- Want online booking, moving (rescheduling) and cancelling. Basically everything the phone line does.
- Go live for spring if possible.

**Customer service manager**
- About a third of calls are "can I move my appointment". Mondays are awful.
- People forget appointments. No-shows are a real problem. Reminders would help.
- Customers should be able to cancel any time, no questions asked.
- Some customers want to book for someone else (elderly parents and so on).

**Legal adviser**
- Text reminders? Email? Legal said something about consent… (*Legal: we need to check what customers agreed to. Don't assume SMS is OK.*)
- Keep booking history, but not forever. Need to check the retention period.

**Branch manager (North)**
- Branches need at least 24 hours' notice of cancellations so staff can rebook the slot.
- Staff need to see the day's appointments first thing.
- Some branches have patchy internet.

**Accessibility lead**
- Must work on phones. Some customers use screen readers.
- Don't rely on colour alone for available and unavailable slots.

**Operations lead**
- It needs to be fast. Really fast.
- 9am on a Monday is the peak; the phone line gets hammered.
- What happens if the SMS provider goes down? Last time nobody noticed for two days.

**Developer (lead)**
- If two people pick the same slot at once, we need to handle it.
- Hold a slot while someone is booking? For how long?

---

**Actions (from the whiteboard)**
- Reminders 24 hours before. Maybe 48? TBC.
- Confirmation after booking, moving or cancelling.
- Can staff override bookings? Didn't get to this.
