---
title: "A new friend, and a second life"
date: 2020-01-27
summary: "A little jQuery plugin that waits for the animation to finish, then a revival of the demo page on GitLab."
tags: ["project"]
status: "published"
period:
  from: 2013-10-07
  to: 2020-01-27
commits:
  from: "158dece"
  to: "ef8861f"
  count: 4
reconstructed: true
generated: true
---
The effect has one rough edge: if you click a link while the page is still fading in, the next page appears out of nowhere. The fix is a small jQuery plugin, added under the name "New friend". Add the class `trigger` to a link, and it waits for the animation to end before it goes anywhere.

The hard part is knowing how long to wait. The delay of the last element depends on the settings, so the plugin has to find it. It looks at every class starting with `anim_`, picks the highest number, and reads that element's `transition-delay`, but only after a transition has ended, because before that the browser returns zero. The comment says it best:

```javascript
// not too fast jQuery! We need to get transition-delay value AFTER animation
// complete, if not we will get 0 value.

$maxValueEl.one('webkitTransitionEnd otransitionend oTransitionEnd msTransitionEnd transitionend', function(e) {
    var transitionDelayValue = $maxValueEl.css("transition-delay");
    ...
});
```

Everything is written for the browsers it targets: a README note says IE10 and up, WebKit and Firefox, and the transition event comes in four vendor-prefixed flavours.

Then the project takes on a different goal: keeping the demo alive. The old demo page is copied into a `public` folder and a CI file is added so GitLab can publish it. Nothing about the effect changes, but now the loader still has a home on the web.
