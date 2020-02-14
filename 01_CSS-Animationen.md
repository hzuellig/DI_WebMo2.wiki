# CSS Animations
* Übersicht: https://www.w3schools.com/css/css3_2dtransforms.asp
* Übersicht Keyframe Animationen: https://www.w3schools.com/css/css3_animations.asp
* Tutorial Transform: https://www.youtube.com/watch?v=PH35-BDak0M
* Tutorial Transition: https://www.youtube.com/watch?v=oYlJR4Le228
* Tutorial Keyframes: https://www.youtube.com/watch?v=PjR97QzOrJM
* Tutorial Animation Fill Mode: https://www.youtube.com/watch?v=irJXZnA3g5U

# Übungen
## Übung1
Platziere eine Form in der Mitte des Screens und animiere über transform einzelne Eigenschaften der Form. <br/>
Beispiel:<br/>
`transform: rotate(20deg);`
## Übung2
Erstelle eine Animation mit Keyframes und weise die Animation deiner Form zu. <br/>
Lasse sie zum Beispiel eine Bewegung machen, indem du sie in der x und y Richtung verschiebst. <br/>
Beispiel:<br/>
`transform: translateY(-100px);`
## Übung3
Mache eine komplexere Animation über verschiedene Layers. Lies dazu den Beitrag unten von Tobias Ahlin. 
## Übung4
Probiere verschiedene Blend-Modes aus und weise sie deiner Form zu.
## Übung5
Probiere eine eigene Timing Function zu erstellen.

## CSS Layered Animations
* https://tobiasahlin.com/blog/curved-path-animations-in-css/

## CSS Custom Bezier Curves
* https://developer.mozilla.org/en-US/docs/Web/CSS/easing-function#Timing_functions

## Mix blend mode
* https://developer.mozilla.org/de/docs/Web/CSS/mix-blend-mode

## SVG
Illustratorzeichnungen können als SVG gespeichert werden. SVG kann in html integriert und über CSS animiert werden.

## SVG Clipping Path
https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/Clipping_and_masking

## Übung6
Erstelle im Illustrator eine Form. Wiederhole die Form über Effekt->Verzerrungs- und Transformationsfilter -> Transformieren. <br/>
Speichere die Zeichnung als SVG und integriere sie in ein html Dokument.<br/>
Animiere die Form über CSS.

## Sass, Access to each child (Animation Delay)
* https://glennmccomb.com/articles/creating-smooth-sequential-animations-with-sass/
* https://webdesign.tutsplus.com/tutorials/watch-and-compile-sass-in-five-quick-steps--cms-28275

## Übung7
Lies das Tutorial über SASS oben. <br/>
Versuche, die Sequenzen deiner Form über einen Animation Delay einzeln zu animieren.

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



# Aufgabe
3 schwarz/weiss Animationen (können auch Varianten derselben Idee sein).<br/>
Ausgehend von einem Werk aus der Op-Art (z.Bsp.) Bridget Riley<br/>
Thema optische Täuschung, Vordergrund, Hintergrund<br/>
**Abgabe 3.3.**<br/><br/>

[[images/BridgetRiley/99_greys.jpg]]<br/>
[[images/BridgetRiley/SozG.gif]]<br/>
