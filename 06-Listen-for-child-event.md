# Exercise: Add event emitter (output) to emit when the card is selected
1. app.component.html - Pass down 'selectCard' method by 'select' (output)
2. card.component.ts - Add new event emitter 'select' (output)
3. card.component.ts - Emit 'select' with card as payload
4. card.component.html - Add click event and call onClick() method to emit event

[Read more](https://angular.io/guide/template-syntax#input-and-output-properties)