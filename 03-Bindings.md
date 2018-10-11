# Exercise: Create 'card' component using Angular CLI
1. terminal - _create card component_
2. app.component.html - _Insert 'card' component into template_

***

# Exercise: Insert 'card' markup and properties
1. card.component.html - _insert following markup_

```html
<div class="card-container">
  <div class="card">
    <div class="front">
      <!-- front content -->
    </div>
    <div class="back">
      <!-- back content -->
      <img src="" alt="">
    </div>
  </div>
</div>
```

2. card.component.ts - _Add 'flipped' property and assign it to 'true'_
3. card.component.ts - _Add 'shield' property and assign it to 'url("../../assets/shield.svg")'_
4. card.component.ts - _Add 'image' property and assign it to '../../../../assets/viking_happy.svg'_
5. card.component.ts - _Add 'name' property and assign it to 'Happy Viking'_

***

# Exercise: Add flipped class, and background for front and back of card using property bindings
1. card.component.html - _Add 'flipped' class to card-container if card is flipped (class binding)_
2. card.component.html - _Add background image style as 'shield' property to front and back of the card (style binding)_
3. card.component.html - _Add image source and alternative text using image and name properties (property binding)_

***

* [Read more - property bindings](https://angular.io/guide/template-syntax#property-binding--property-)
* [Read more - class bindings](https://angular.io/guide/template-syntax#attribute-class-and-style-bindings)
* [Read more - style bindings](https://angular.io/guide/template-syntax#attribute-class-and-style-bindings)