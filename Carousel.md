# Carousel
1 van de 3 opdrachten die ik heb gedaan was de carousel zo heb ik het gemaakt:

## Code

### PE Stap 1: basis html

dit is het essentiële van de html als niks het doet zie je in ieder geval de content.
In dit geval is het het belangrijkste voor elke gebruiker om de quotes te zien met of zonder styling, daarom maakt dit het essentieelste.
``` HTML
<h1>Carrousel</h1>
		<section>
			<article>
				<blockquote id="one">“Websites leren bouwen, én praktijkervaring opdoen?”</blockquote>
			</article>
			<article>
				<blockquote id="two">“FDND is de enige HBO-opleiding voor Frontend Development in Nederland, in twee jaar stomen wij jou klaar voor het werkveld”</blockquote>
			</article>
			<article>
				<blockquote id="three">“Je werkt bij ons aan échte projecten voor échte opdrachtgevers”</blockquote>
			</article>
			<article>
				<blockquote id="four">“In het studiomodel werken studenten onder begeleiding van coaches en experts uit het vakgebied aan praktijkgerichte opdrachten”</blockquote>
			</article>
			<article>
				<blockquote id="five">“Bij FDND leer je websites bouwen en andere belangrijke skills die jij in de praktijk toe kan passen”</blockquote>
			</article>
			<article>
				<blockquote id="six">“Een Associate degree-opleiding is een tweejarige hbo-opleiding op niveau 5”</blockquote>
			</article>
		</section>
```

### PE Stap 2: Styling
bij de 2e stap komt css kijken waardoor het er mooi uitziet.
Hierdoor kan het al lastiger worden voor oudere devices om helemaal mee te gaan en zouden ze eventueel de styling overslaan.

``` CSS
html{
				scroll-behavior: smooth;
			}
			section{
				display: flex;
				overflow-x: auto;
				font-weight: bold;
				font-style: italic;
				font-size: 1.5em;
				scroll-snap-type: x mandatory;
				overscroll-behavior-x: contain;


				
			}
			article{
				scroll-snap-align: center;
				text-align: center;
				background: var(--purple);
				padding-block: 3em 0 0;
				margin: 2em ;
				width: 60vw;
				height: 50vh;
				flex-shrink: 0;
			}

			article:nth-child(2n){
				background: var(--yellow);
			}

			article:nth-child(3n + 1){
				background: var(--green);
			}
```

### PE Stap 3: extra functies
Deze codes zijn voor browser die nieuwer zijn en nieuwe dingen ondersteunen. In dit geval zijn het styling geven aan children. Veel oudere devices ondersteunen dit niet. Ook Was linken in dezelfde files niet heel oud.
CSS
``` CSS
			article:nth-child(2n){
				background: var(--yellow);
			}

			article:nth-child(3n + 1){
				background: var(--green);
			}
```
HTML
``` HTML
<a class="navbar" href="#one">1</a>
		<a class="navbar" href="#two">2</a>
		<a class="navbar" href="#three">3</a>
		<a class="navbar" href="#four">4</a>
		<a class="navbar" href="#five">5</a>
		<a class="navbar" href="#six">6</a>
```