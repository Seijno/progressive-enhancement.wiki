# Switch
Voor de laatste opdracht deed ik een switch knop maken.

## PE Stap 1: basis html
hier komt alleen het essentieelste van de html. Opvallend is dat het geen form nodig heeft om te maken, wel als je het een functie wilt maken, dan heeft het values nodig en dat is te doen met een form.
```HTML
		<label class="switch">
			<input type="checkbox">
			<span class="slider round"></span>
		  </label>
``` 
## PE Stap 2: styling
Hier is de eenvoudige styling. Veel hiervan is styling wat werkt op de meeste browsers/devices. Verder heeft het geen functies dus zal er verder niet veel veranderen mocht iets toch niet ondersteund worden.
```CSS
.switch {
			position: relative;
			display: inline-block;
			width: 60px;
			height: 34px;
			}

			.switch input { 
				opacity: 0;
				width: 0;
				height: 0;
			}

			.slider {
			position: absolute;
			cursor: pointer;
			top: 0;
			left: 0;
			right: 0;
			bottom: 0;
			background-color: #ccc;
			}

			.slider:before {
			position: absolute;
			content: "";
			height: 26px;
			width: 26px;
			left: 4px;
			bottom: 4px;
			background-color: white;
			}
```

## PE Stap 3: complexere code
Deze code zorgt voornamelijk voor het switchen van de knop en het smooth te maken, op oude apparaten switched het wel maar niet met de mooie animatie. Dit komt omdat de transform/webkit niet ondersteunend is op oude devices en zelfs op sommige browsers.

```CSS
                        input:checked + .slider {
			background-color: #2196F3;
			content: "aan";
			}

			input:checked + .slider:before {
			-webkit-transform: translateX(26px);
			-ms-transform: translateX(26px);
			transform: translateX(26px);
			}

			.slider.round {
			border-radius: 34px;
			}

			.slider.round:before {
			border-radius: 50%;
			}
```