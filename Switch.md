# Switch
Voor de laatste opdracht deed ik een switch knop maken.

## Stap 1: basis html
hier komt alleen het essentieelste van de html.
```HTML
		<label class="switch">
			<input type="checkbox">
			<span class="slider round"></span>
		  </label>
``` 
## Stap 2: styling
Hier is de eenvoudige styling.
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
			-webkit-transition: .4s;
			transition: .4s;
			}

			.slider:before {
			position: absolute;
			content: "";
			height: 26px;
			width: 26px;
			left: 4px;
			bottom: 4px;
			background-color: white;
			-webkit-transition: .4s;
			transition: .4s;
			}
```

## Stap 3: complexere code
Deze code zorgt voornamelijk voor het switchen van de knop en het smooth te maken, op oude apparaten switched het wel maar niet met de mooie animatie.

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