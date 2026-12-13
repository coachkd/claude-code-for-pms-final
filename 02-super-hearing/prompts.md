# 02 · Super Hearing: prompts

**Context:** You joined Rook two weeks ago as PM on Dispatch.
Release 4.2 shipped on 12 August, just before you arrived, and
landed badly. Last session you built a context file and met the
company.

You still do not know what actually went wrong.

At the end of this session, type `wrap up`. Claude Code saves the
prompts you wrote yourself and, below, your main findings from what you
read in the qualitative data: the interviews, the tickets and the
comparison of the two. It then saves your work to GitHub.

---

### 1.
Give me a summary of where I am in this project

### 2.
Should I close the open items first?

### 3.
I need to dig a little deeper into these interviews.  What's the common theme between these

### 4.
Group the responses into themes

### 5.
What would good look like?

### 6.
What are we measuring now?  And what should we be measuring

### 7.
Who's wen?

### 8.
WHAT IF ANYTHING DID YOU leave out in these analysis

### 9.
Allright, then help me fill in the findings, based on the interviews, the trouble with 4.2 is.....

### 10.
Compare the interviews and tickets for Lab C

### 11.
Before you save it, explain this in plain english for me

### 12.
What can I trust in this data?

### 13.
What are the two options for sentence to save

### 14.
I like option 1 better since it's more precise

---

## What I found

**Lab A, the interviews:** Based on the interviews, the trouble with 4.2 is that responders who want the work are losing callouts. Three of four handlers describe a callout going to someone else before their responder could answer, and two say it happens more than it used to. Two describe responders going quiet for whole weeks while others are overloaded. Handlers find out secondhand, from their responders, not from the console. None can say why it's happening, and most shrug it off, so this is likely under-reported. Caveats: four handler interviews from console research, no responders' own accounts, no dates or timings, and some incidents may predate 4.2.

**Lab B, the tickets:** Based on the tickets, here is what we found: tickets rose about 3.5x after 4.2 (from ~8 to ~27 a week), and two new complaints appeared that weren't there before. About two thirds say a responder's phone has gone quiet for days, even though availability and tags are set correctly. These come mostly from two handlers (The Undertow, Farlight; ~12 pings a week down to 1–2), with smaller drops for Ashgrove and Halfmoon. About a third say a ping vanished while the responder was reaching for the phone, spread across 11 responders, starting on release day. Twice the two meet: the first ping after days of silence is gone before it can be answered. Nearly all of these tickets are still open and unanswered. Distance complaints, common before 4.2, stopped. Filter persistence adds 14 tickets, mostly resets and shared computers. Caveats: ticket counts reflect which handlers keep writing, and three of the four interviewed handlers filed nothing about 4.2.

**Lab C, both piles:** The trouble with 4.2 is that willing responders are losing callouts in two linked ways. Pings vanish before the responder can answer, which is widespread and started on release day. And some responders' pings have dried up for days at a time, which is concentrated and under-reported. Where both happen, a responder waits days and then loses the one ping that arrives. The interviews and tickets agree on this but describe almost entirely different responders: the tickets come from handlers who keep writing, the interviews from handlers who shrug it off. So neither shows how many responders are affected, and neither captures the responders now getting too much work. Nobody at Rook has told handlers why; the tickets are still open. Sizing it and finding the cause needs the ping data, not more reading.
