Custom properties (sometimes referred to as CSS variables or cascading variables) are entities defined by CSS authors that contain specific values to be reused throughout a document.The same color might be used in hundreds of different places, requiring global search and replace if that color needs to change. Custom properties allow a value to be stored in one place, then referenced in multiple other places. These are the Custom properties I used for this project.

## Code

``` css

:root {
    /* Main */
    --primary: #333;
    --secondary: black;
    --tertiary: #ccc;
    --quaternary: white;
    
    /* Details */
    --size: 3.1em;
    --indicator: red;
    --shadow: black;
    --lights-highlight: 0 0 2em .5em #09ff00;
    --lights-on: #09ff00;
    --iris: #7db5e0;
    --spark: linear-gradient(to bottom, #ffcf3f 0%, #fff2cb 50%, #ffcf3f 100%);
    --spark-shadow: #f9bb03b3;

    /* Body colors */
    --body-gloss:#bad0de;
    --body-base:#516978;
    --body-darkBase:#3c4e5a;

    --body: linear-gradient(to left, var(--body-base), var(--body-gloss), var(--body-base));
    --shoulder: linear-gradient(to bottom, var(--body-darkBase), var(--body-gloss), var(--body-darkBase));
    --vault: linear-gradient(to bottom, var(--body-base), var(--body-gloss), var(--body-darkBase));
    --legs: linear-gradient(to right, var(--body-darkBase), var(--body-gloss), var(--body-base));
    --ears: linear-gradient(to right, #3c3f41, #bebdbd, #686d70);

    /* Motherboard */
    --blocks: #81C361;
    --motherboard: #051100;
    --slider-thumb: linear-gradient(to bottom, #092c06, #81fd75, #092c06);
    --slider: linear-gradient(to right, #d69d22,#e6e6e6,#d69d22);
}

```