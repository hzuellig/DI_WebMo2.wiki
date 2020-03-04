# p5js
## Sound Tutorial von Daniel Shiffmann
https://www.youtube.com/playlist?list=PLRqwX-V7Uu6aFcVjlDAkkGIixw70s7jpW

## Referenz Oscillator
https://p5js.org/reference/#/p5.Oscillator


## The Nature of Code (Daniel Shiffman)
* https://github.com/nature-of-code/noc-examples-p5.js?files=1 (Code in p5.js)
* https://www.youtube.com/watch?v=6vX8wT1G798 (Tutorial Sessions zu Nature of Code)
* https://natureofcode.com/ (Website)

## Tutorial zu Classes (Object-Oriented Programming) in JavaScript
* https://www.youtube.com/watch?v=T-HGdc8L-7w

## Tutorial textToPoints in p5
* https://www.youtube.com/watch?v=4hA7G3gup-4
* https://p5js.org/reference/#/p5.Font/textToPoints

## Repetition Loops
* Loops: https://exorciser.ch/di/four/kickprog/repetition <br/>
* Daniel Shiffmann erklärt Loops

## SVG Path Notation
https://www.w3schools.com/graphics/svg_path.asp<br/>

## SVG Shapes in p5.js
p5.js selber hat keine Schnittstelle, um SVG's als geometrische Objekte einzulesen. (Sie werden als Bitmaps eingelesen). 
Aber die canvas API bietet direkt Zugriff und kann in p5.js integiert werden. <br/>Beispiel: <br/>
`let g = new Path2D("M611.8,269.2v-31.5h112.8c0.3,2.4,0.3,4.8,0.3,7.2l0.3-0.3c4.5,76.5-39.3,115.8-93.9,115.8c-60.3,0-104.4-43.5-104.4-110.4c0-60.9,41.4-110.4,104.4-110.4c32.1,0,59.1,15.6,76.2,35.4l-23.4,25.8c-13.2-18.3-33.3-28.5-51.9-28.5c-43.2,0-66.3,35.7-66.3,77.7c0,47.1,24.3,78,66.3,78c26.7,0,54.3-16.2,55.5-58.8H611.8z");`<br/>
`this.drawingContext.beginPath();`<br/>
`this.drawingContext.fill(g);`<br/>
https://developer.mozilla.org/en-US/docs/Web/API/Path2D/Path2D<br/>


## SVG Path Properties als cartesianische Koordinaten auslesen 
https://github.com/rveciana/svg-path-properties <br/>
Javascript Library, die Zugriff auf SVG Elemente bietet. Koordinaten an einem gegebenen Punkt können ausgelesen werden. 
Beispiel: <br/>
`let meinsvgpath="M328.7,143.8h68.1c47.4,0,65.1,30,64.2,57.6c-0.3,15.6-6.9,33-27.3,43.2c29.7,8.4,40.5,29.4,40.5,53.7c0,26.1-17.7,57.9-72.3,57.9h-73.2V143.8z";`<br/>
`let properties = new svgPathProperties.svgPathProperties(meinsvgpath);`<br/>
  `let sep = properties.getTotalLength()/30;`<br/>
  `for (let i = 0; i <=30; i++) {`<br/>
            `let pos = properties.getPropertiesAtLength(parseInt(i*sep));`<br/>
            `console.log(pos); //pos enthaelt x,y,tangentX,tangentY`<br/>
  `}`<br/>