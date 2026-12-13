---
title: "The body says off, then on"
date: 2013-10-07
summary: "A page-load effect made of one LESS file, a loop and a single class switch."
tags: ["project"]
status: "published"
period:
  from: 2013-09-27
  to: 2013-10-07
commits:
  from: "6663bb1"
  to: "5837612"
  count: 6
reconstructed: true
generated: true
---
The whole trick fits in one sentence: the body starts with the class `off`, and when the page has loaded you switch it to `on`. Every element in between reacts to that switch with a CSS3 transition. The README's example is a dozen lines of HTML and a toggle:

```javascript
$(window).load(function() {
  $('body').toggleClass('on off');
});
```

The first real file is a LESS file of about a hundred lines, and it's a settings panel for animation. Opacity and scale each get a start value, a finish value, a speed, a delay and an easing curve, separately for "in" and "out":

```less
@iterations: 8;	// number of elements to apply effects on
@delay: 0.15; 	// delay between elements transitions

@scale_start: 			1.1;
@scale_start_inv:		0.9;
@scale_finish:			1;
@scale_easing_in:		cubic-bezier(0.175, 0.885, 0.320, 1.275);
@scale_easing_out:		cubic-bezier(0.600, -0.280, 0.735, 0.045);
```

The part I like is the loop. LESS can't write one class per element by hand, so a recursive mixin generates `.anim_1`, `.anim_2` and so on, each with a transition delay a bit later than the last. That's how the page appears element by element, like a curtain going up:

```less
.loopingClass (@index) when (@index > 0) {
	.anim_@{index} {
		.off &, &.off {
			.transition-delay(((unit(@iterations, s)) - @index) * @delay);
		}
		.on &, &.on {
			.transition-delay(@opacity_delay_in + (@index * @delay));
		}
	}
	.loopingClass(@index - 1);
}
```

The loop is credited in the source to a blog post. Good: the best idea in the file is borrowed, and says so.

Documentation arrives in two rounds, both named after documentation ("Better documentation", then "better docs"). Then a "Nightly build :)" adds the compiled CSS, a layout stylesheet and an example page, so people can see the effect without compiling anything. A note in the LESS file warns that older LESS compilers choke on the loop, and suggests the escaped version. Another comment says the zoom effect makes a horizontal scrollbar appear, so the body gets `overflow-x: hidden`.
