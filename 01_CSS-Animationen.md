# CSS Animations Tutorials, Referenzen
* Übersicht Transform: https://www.w3schools.com/css/css3_2dtransforms.asp
* Übersicht Keyframe Animationen: https://www.w3schools.com/css/css3_animations.asp
* Übersicht Transition: https://www.w3schools.com/css/css3_transitions.asp
* Tutorial Transform: https://www.youtube.com/watch?v=PH35-BDak0M
* Tutorial Transition: https://www.youtube.com/watch?v=oYlJR4Le228
* Tutorial Keyframes: https://www.youtube.com/watch?v=PjR97QzOrJM
* Tutorial Animation Fill Mode: https://www.youtube.com/watch?v=irJXZnA3g5U

# Beispiele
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
(Die Animation mit dem Namen xAxis ist in CSS definiert)<br/>


## SVG Filter
https://tympanus.net/codrops/2019/02/19/svg-filter-effects-creating-texture-with-feturbulence/

## CSS Animation vorwärts und rückwärts abspielen <br/>
`animation-direction: normal|reverse|alternate|alternate-reverse|initial|inherit;`<br/>
https://www.w3schools.com/cssref/css3_pr_animation-direction.asp<br/>
d.h. `animation-direction: normal` für vorwärts und `animation-direction: reverse` für rückwärts

## Immer das das n-te Element ansprechen
Javascript Modulo https://www.w3schools.com/js/js_arithmetic.asp <br/>
`if(id%2 == 0){` <br/>
  `//do something` <br/>
`}`<br/>
Führt eine Aktion auf jedem zweiten Element aus. <br/>
Der Modulo gibt den ganzzahligen Rest der Teilung zurück. <br/>
Bsp Modulo von 3:<br/>
0 / 3 -> 0 Rest 0<br/>
1 / 3 -> 0 Rest 1<br/>
2 / 3 -> 0 Rest 2<br/>
3 / 3 -> 1 Rest 0<br/>
4 / 3 -> 1 Rest 1<br/>
etc.<br/>
Ihr seht, bei jeder dritten Iteration ist der Rest 0 --> jedes dritte Element kann so angesprochen werden.


***


# Übungen

Sammeln der Übungen in einer gemeinsamen Repository: <br/>
https://github.com/digitalideation/studio_webmobile2_2020 <br/>

## Übung1
Platziere eine Form in der Mitte des Screens und animiere über transform einzelne Eigenschaften der Form. <br/>
Beispiel:<br/>
`transform: rotate(20deg);`<br/>
Weise die Transformation über einen Hover zu und benutze Transition, um die Länge der Animation zu steuern.<br/>
`transition: all 2s;`<br/>
Beispiel auf Codepen: https://codepen.io/braican/pen/kyHFc <br/>
Übersicht aller Eigenschaften, die animiert werden können: <br/>
https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_animated_properties
## Übung2
Lies nochmals die Animation Properties: https://www.w3schools.com/css/css3_animations.asp <br/>
Erstelle eine Animation mit Keyframes und weise die Animation deiner Form zu. <br/>
Beispiel auf Codepen: https://codepen.io/tutsplus/pen/dXkppB

## Übung3
Lies den Artikel über Timing Functions: https://tympanus.net/codrops/css_reference/timing-function_value/<br/>
Probiere verschiedene `transition-timing-function` aus. <br/>
Generier eine eigene Cubic-Bezier Kurve mit diesem Tool: https://cubic-bezier.com/

## Übung4

Lies den Beitrag von Tobias Ahlin: https://tobiasahlin.com/blog/curved-path-animations-in-css/<br/>
Mache eine komplexere Animation über verschiedene Layers. <br/>
Falls ihr svg Elemente per CSS je um ihr eigenes Zentrum drehen (oder skalieren) wollt:<br/>
`transform-box: fill-box;`<br/>
`transform-origin: center;`<br/>
auf das Element setzen<br/>

## Übung5
Probiere verschiedene Blend-Modes aus und weise sie deiner Form zu. <br/>
https://developer.mozilla.org/de/docs/Web/CSS/mix-blend-mode <br/>
Beispiel: https://codepen.io/hzuellig/pen/gOpmpwZ <br/>
Beziehe dich auf die Vordergrund/Hintergrund Themen der Op-Art.<br/>

## Übung6
Triggere die Animation über ein Event. (Javascript, JQuery). <br/>
Beispiel oben.<br/>
**Zusatz für Fokus Informatik**<br/>
Triggere den Event über den Socketserver. Regel: nur ein Client darf aufs Mal abspielen. <br/>

## Übung7
Beispiel: [SVG Clipping](files/mask1.zip) <br/>
Studiere das Beispiel -- ein SVG Pfad wird hier als Maskierung benutzt. Zusätzlich wird er animiert. <br/>
Mehr Info zu SVG Clipping Path<br/>
https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/Clipping_and_masking<br/>
Baue ein eigenes Beispiel, in dem eine Form als Maskierung benutzt wird. <br/> 
Beziehe dich auf die Vordergrund/Hintergrund Themen der Op-Art.<br/>

# Aufgabe Sprint 1
1 schwarz/weiss Animation<br/>
Ausgehend von einem Werk aus der Op-Art (z.Bsp.) Bridget Riley<br/>
https://github.com/hzuellig/DI_WebMo2/wiki/07_Weitere-visuelle-Referenzen<br/>
Thema optische Täuschung, Vordergrund, Hintergrund<br/><br/>
Überlege dir, welche Bewegung im gewählten Bild optisch bereits angelegt ist.<br/>
Versuche, diese Bewegung umzusetzen. Du hast pro Client 10 sec Zeit für deine Animation. <br/><br/>
Lass die Bewegung sequentiell über verschiedene Screens laufen. <br/>
Unterstütze sie allenfalls mit einer zweiten Bewegung, wie einer roten Linie, die von links nach rechts läuft.<br/>

**Abgabe 3.3.**<br/><br/>

[[images/BridgetRiley/99_greys.jpg]]<br/>

