## Creating an Element in SVG

Unlike DOM elements, SVG elements must be created with a namespace for the animations to work.

```js
// Small helper function to create SVG elements
function createSVGElement(tag, attrs) {
  // document.createElement() will *NOT* work here. The Namespace is critical.
  const elm = document.createElementNS('http://www.w3.org/2000/svg', tag);
  for (const [key, value] of Object.entries(attrs)) {
    elm.setAttribute(key, value);
  }
  return elm;
}
```

## Animation

### animateMotion

The animateMotion element moves the element along a [path](https://developer.mozilla.org/en-US/docs/Web/SVG/Element/path).

```js
// Create the animation element.
const elmAnim = createSVGElement('animateMotion', {
  dur: '4s',
  repeatCount: 'indefinite',
  path,
});
// Update the element and add the animation.
// Reset cx,cy because they act as an offset to the path position.
elmToBeAnimated.setAttribute('cx', 0);
elmToBeAnimated.setAttribute('cy', 0);
elmToBeAnimated.appendChild(elmAnim);
```


### animate

The animate element changes an attribute of its parent over time.

```js
const elmAnim = createSVGElement('animate', {
  'attributeName': 'cx',
  'values': '70;400;70',
  'dur': '5s',
  'repeatCount': 'indefinite',
});
// Update the element and add the animation.
elmToBeAnimated.appendChild(elmAnim);
```