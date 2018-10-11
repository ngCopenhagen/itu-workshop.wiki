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
6. card.component.scss - Add the styling to the card component
```scss
$width: 100px;
$height: $width;

.card-container {
  perspective: 1000px;
}

.card-container.flipped .card {
  transform: rotateY(180deg);
}

.card-container,
.front,
.back {
  width: $width;
  height: $height;
}

.card {
  transition: 0.6s;
  transform-style: preserve-3d;
  position: relative;
}

.front, .back {
  //background: url('../../assets/shield.svg') no-repeat;
  backface-visibility: hidden;
  position: absolute;
  top: 0;
  left: 0;
  display: flex;
  justify-content: center;
  align-items: center;
}

.front {
  z-index: 2;
  transform: rotateY(0deg);
}

.back {
  transform: rotateY(180deg);

  img {
    width: 50%;
    height: 50%;
  }
}
```

***

# Exercise: Add flipped class, and background for front and back of card using bindings
1. card.component.html - _Add 'flipped' class to card-container if card is flipped (class binding)_
2. card.component.html - _Add background image style as 'shield' property to front and back of the card (style binding)_
3. card.component.html - _Add image source and alternative text using image and name properties (property binding)_

***

* [Read more - property bindings](https://angular.io/guide/template-syntax#property-binding--property-)
* [Read more - class bindings](https://angular.io/guide/template-syntax#attribute-class-and-style-bindings)
* [Read more - style bindings](https://angular.io/guide/template-syntax#attribute-class-and-style-bindings)