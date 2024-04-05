# Rating
Voor de 2e opdracht koos ik voor een rating mechanisme.

## PE Stap 1: basis html

Alleen het essentieelste staat hierin. In dit geval is het een simpele form met daarin 5 inputs voor de rating, zonder styling blijft dit een enkelvoudige en een werkzaam formulier.
``` HTML
                       <form method="post">

			<div class="rate">
				<input type="radio" id="star5" name="rate" value="5" />
				<label for="star5" title="text">5 stars</label>
				<input type="radio" id="star4" name="rate" value="4" />
				<label for="star4" title="text">4 stars</label>
				<input type="radio" id="star3" name="rate" value="3" />
				<label for="star3" title="text">3 stars</label>
				<input type="radio" id="star2" name="rate" value="2" />
				<label for="star2" title="text">2 stars</label>
				<input type="radio" id="star1" name="rate" value="1" />
				<label for="star1" title="text">1 star</label>
			  </div>
			  <input type="submit">

		</form>
```
## PE Stap 2: styling
Voor de rating heb ik veel css nodig gehad enkel doe ik hier de eenvoudige css code. Hier valt niet heeeel veel over te vertellen.
```CSS
                *{
			margin: 0;
			padding: 0;
		}
		.rate {
			float: left;
			height: 46px;
			padding: 0 10px;
	        }
```

## PE Stap 3: complexere code.
Dit is alleen bedoelt voor sommige (nieuwere) apparaten. Hier zie je veel verschillende tekens voorbij komen zoals '> , ~ , :hover , :checked en :not' Dit zijn functies die niet alle devices ondersteunen daarentegen wordt het wel ondersteund in veel browsers. Verder vertel ik in de code dat met bepaalde condities het een styling moet toepassen. 
```CSS
.rate:not(:checked) > input {
	position:absolute;
	top:-9999px;
	}
.rate:not(:checked) > label {
	float:right;
	width:1em;
	overflow:hidden;
	white-space:nowrap;
	cursor:pointer;
	font-size:30px;
	color:#ccc;
}
.rate:not(:checked) > label:before {
	content: '★ ';
}
.rate > input:checked ~ label {
	color: #ffc700;    
}
.rate:not(:checked) > label:hover,
.rate:not(:checked) > label:hover ~ label {
	color: #deb217;  
}
.rate > input:checked + label:hover,
.rate > input:checked + label:hover ~ label,
.rate > label:hover ~ input:checked ~ label {
	color: #c59b08;
			}
```
Alhoewel dit minder ondersteund wordt zag ik dat tijdens het testen het wel doet op sommige oude apparaten.
