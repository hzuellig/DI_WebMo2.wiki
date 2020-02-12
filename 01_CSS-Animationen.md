# CSS Animations
* Übersicht: https://www.w3schools.com/css/css3_animations.asp
* Tutorial Transform: https://www.youtube.com/watch?v=PH35-BDak0M
* Tutorial Transition: https://www.youtube.com/watch?v=oYlJR4Le228
* Tutorial Keyframes: https://www.youtube.com/watch?v=PjR97QzOrJM
* Tutorial Animation Fill Mode: https://www.youtube.com/watch?v=irJXZnA3g5U


## CSS Layered Animations
* https://tobiasahlin.com/blog/curved-path-animations-in-css/

## CSS Custom Bezier Curves
* https://developer.mozilla.org/en-US/docs/Web/CSS/easing-function#Timing_functions

## Mix blend mode
* https://developer.mozilla.org/de/docs/Web/CSS/mix-blend-mode

## Trigger CSS Animation mit JQuery
* https://codepen.io/Orb89/pen/zvOEWM <br/> <br/>
Zuweisung der Animation über JQuery: <br/>
`$('.dotcontainer').css({`<br/>
          ` 'animation-name':'xAxis'`<br/>
       ` });`<br/>
Die Animation selber ist in CSS definiert:<br/>

`.dotcontainer {`<br/>
			`animation-fill-mode: forwards;`<br/>
			`animation-duration:10s;`<br/>
			`animation-iteration-count:1;`<br/>
			`animation-timing-function:cubic-bezier(0.02, 0.01, 0.21, 1);`<br/>
	`}`<br/>

## Sass, Access to each child (Animation Delay)
* https://glennmccomb.com/articles/creating-smooth-sequential-animations-with-sass/
* https://webdesign.tutsplus.com/tutorials/watch-and-compile-sass-in-five-quick-steps--cms-28275
