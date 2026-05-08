Significant design decisions we made throughout the project.

## Feature-based module layout
Initially, Ktor scaffold split code by layer (`routes/`, `services/`, `tables/`). After ~5 features cross-feature coupling was hard to follow.
We then restructured to feature-based modules, such as auth, diary, recipes, with each folder containing its own routes and Exposed tables.

## Visual identity change
The first identity used an Anthropic-inspired look, with ivory base, slate text, clay accent, Inter + Playfair Display.
UX testing Round 1 revealed that this seemed 'clinical' and not welcoming enough.

We then undertook a full redesign, changing to a cream / sage / terracotta palette, Plus Jakarta Sans, soft rounded geometry. 

## Renaming the website from Good Food to Sage
We thought that Good Food seemed too generic, and renamed to Sage as this better signals to the consumer the purpose of our system (sage being a herb and having connotations to home cooking and health).
We also created a custom green logo featuring a sage leaf.

## Created a public landing page
**Trigger.** `/` redirected straight to `/login` for everyone. New
visitors had no way to evaluate the product before committing to
register.
Our original system redirected straight to login, and we felt that a landing page would elevate the website and make it seem more professional

## Liquid glass card system
We felt that flat cream cards on a flat cream page lacked depth, so we implemented translucent cards with `backdrop-filter` blur, multi-layer inset highlights, and atmospheric backdrop layer. However, this caused the sidebar to become blurry on mobile, which was later fixed.

## H2 to PostgreSQL on Render
Render's free tier wipes the container filesystem on every redeploy, so the demo would lose all data on every push.
Switched to PostgreSQL, fall back to H2 in dev mode. Still using Exposed ORM.

## Messaging logic
Initially, a subscriber could only message their assigned professional. We later changed this so that any user could message anyone.

## Mobile messaging
**Trigger.** On phones the chat layout showed conversation rail + chat
side-by-side in a tiny grid. Both panels too narrow, chat unreadable.
On mobile, the conversations and chat panels showed side by side and were both unreadable. This was changed so the page becomes single pane below 840px, so the chat fills the whole window and conversation list disappears when a chat is open.