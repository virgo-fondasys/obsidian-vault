Add event track duration/time spent

**We’re planning to add an event to track user duration/time spent.**  
Assuming this is technically possible, we’ll do some research first.
### **Questions**

**Q1:** In what conditions should we stop counting the time?
1. When the user switches tabs?
2. When the user navigates to another page?
3. When the user closes the tab?
4. When the user refreshes the page?
Answer: The timer should stop in all four cases — when the user switches tabs or applications, navigates to another page, closes the tab, or refreshes the page — to ensure each engagement session is tracked cleanly.

**Q2:** On the article page, we have a finite article section.  
If the user scrolls to the finite article, should we:
- stop tracking time for the first article and start a new timer for the finite one,  
    **or**
- keep counting continuously until one of the conditions above happens?
Answer: When a user scrolls to a finite scroll article, a new timer should start for that content. If they later scroll back up to the original article, another timer should begin for it again. This means there could be multiple timers per session (e.g. one for the top article, one for the finite article, and a third if they return to the first).

**Q3:** What properties do you need for the time spent event?
Answer: The most essential properties to record are region, pathname, title, and content_type, as these are enough to identify and contextualize each piece of content.

**Q4:** Should we implement this event on all pages or only specific ones?
Answer: Ideally, we would track time across all pages, but to manage Amplitude event limits, we should prioritise articles → guides → venues. To reduce event volume, the event should fire once per content per session (or once when the user leaves the page), capturing the total engaged time instead of sending frequent heartbeats.

Note From jack: I think we want to avoid firing so many counter events.
Im not sure if this is possible, we can fire a timer event when the session is finished, can just use the default amplitude end session logic.
And this timer event shows the time of the entire session, and it will have a property map that shows how many pathname are there and each pathname's time spent respectively.
Just an idea, but probbaly not feasible



Note For Developer:
**You cannot rely on `pagehide`, `beforeunload`, and `unload` events to fire on mobile platforms.** This is not a bug in your favorite browser; this is due to how all mobile operating systems work. An active application can transition into a "background state" via several routes:

- The user can click on a notification and switch to a different app.
- The user can invoke the task switcher and move to a different app.
- The user can hit the "home" button and go to homescreen.
- The OS can switch the app on users behalf - e.g. due to an incoming call.
- 
Once the application has transitioned to background state, it may be killed without any further ceremony - e.g. the OS may terminate the process to reclaim resources, the user can swipe away the app in the task manager. As a result, you should assume that "clean shutdowns" that fire the `pagehide`, `beforeunload`, and `unload` events are the exception, not the rule.

To provide a reliable and consistent user experience, both on desktop and mobile, the application must use [Page Visibility API](http://w3c.github.io/page-visibility/#introduction) and execute its session save and restore logic whenever `visibilityChange` state changes. This is the only event your application can count on.
Source:
https://www.igvita.com/2015/11/20/dont-lose-user-and-app-state-use-page-visibility/