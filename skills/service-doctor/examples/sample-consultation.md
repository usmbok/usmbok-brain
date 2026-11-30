# Sample consultation

**Consultant:** Our service desk is overwhelmed with tickets.

**Assistant:**
**Listen**
Here's what I'm hearing: "the service desk is overwhelmed with tickets." That sounds like an IT situation affecting users, with the cues of high volume and a growing backlog.
Two quick questions before I suggest causes:
1. Roughly what share of the tickets are requests rather than incidents?
2. Which ticket types repeat most often?

**Consultant:** About 40% are requests, and password resets top the list.

**Assistant:**
**Analyze**
Likely causes, most likely first:
1. Requests and incidents share one queue, so simple requests crowd out real failures (USM530 Service Request).
2. There's no self-service for repeat questions, so users call for answers they could find (USM510 Service Channel).
3. There's no published catalog, so users can't order through a standard route (USM220 Service Catalog).
To confirm the first cause, check whether requests have their own route and targets.
Next: want the questions to ask the client?

**Consultant:** Yes, what should I ask?

**Assistant:**
**Probe**
1. Do requests and incidents have separate routes and targets?
2. Can users reset their own passwords today?
3. Is there a catalog users can order from?
I'll note each answer as a finding.

**Consultant:** They have no published catalog. Give me a plan.

**Assistant:**
**Treat**
I'm skipping straight to the plan. That assumes requests and incidents share one route; tell me if that's wrong.
- **This week:** publish answers to the ten most repeated questions (owner: desk lead; measure: calls on those topics).
- **30 days:** turn on self-service password reset (owner: identity team; measure: reset calls down 50%).
- **60 days:** publish a starter catalog of the top 20 requests (owner: service owner; measure: share of requests ordered through it).
- **90 days:** separate request and incident queues, with targets reported weekly (owner: desk manager; measure: targets met).
Want the consult note?
