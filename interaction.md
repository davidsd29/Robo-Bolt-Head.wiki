My robot is actually a large form that the user interacts with.

I used 11 elements that the user could interact with:

-   1 Slider
-   1 input field
-   3 Radio buttons
-   6 Checkboxes

## Functions

The elements all have different functions:

### text field
The user can enter wanted text in the input field. The moment something is typed the robot responds to it. The input field checks if the value entered matches the pattern of the input field. If the entered text matches the pattern a function is executed.
``` html
    <input type="text" name="text" pattern="(j|J)+avascript">
```

This was a tricky one to make. I use the pattern I put in the html tag and the ':valid, :not(), :placeholder-shown selectors to execute it correctly.

``` css
    :has([type="text"]:valid:not(:placeholder-shown))
```
The reason I use the ':not()' in combination with the ':placeholder-shown' is because otherwise the input field is immediately valid, which we don't want. So by using those two it has other conditionbn that it also has to meet before it is activated.

### Radio Buttons

The radio buttons are used to determine the electricity of the robot. The radio buttons have the same name because that way the brewer knows that they belong together and only 1 can be selected. They all have a different value.

``` html

    <label><input type="radio" name="electricity " value="low"></label>
    <label><input type="radio" name="electricity" value="normal"></label>
    <label><input type="radio" name="electricity" value="high"></label>

```

### Slider

In the robot's motherboard, a slider is used. The slider unfortunately required javascript for it. The slider through the script.js puts the value in a custom propertie. This allows me to use it in my css files. The slider controls the position of the eyes.

Normally you cannot animate a gradient. But through custom properties you can. You manually have to write that your property is a property because otherwise the browser won't know it. When this is done you can throw a transition on it for the property.

``` css
    background-image: radial-gradient(circle at var(--eye-value, 50%) var(--y, 50%), var(--secondary) 20%, var(--iris) 20% 35%, var(--secondary) 35% 37%, var(--quaternary) 37%);
    transition: 1s --eye-value ease-in, 1s --y ease-in;  


@property --eye-value {
    syntax: "<length-percentage>";
    inherits: true;
    initial-value: 95%;
}

@property --y {
    syntax: "<length-percentage>";
    inherits: true;
    initial-value: 70%;
}
```

### Check Boxes

With the checkboxes, the uses can transform the rbot. This includes changing the color, changing the formen and opening the robot. Most of the checkboxes are in the robot's motherboard because they are actually settings that you as a user are not allowed to touch.

## Feedback

During the feedback calls, I showed my work. And then others and I noticed that it was quite difficult to control the motherboard with the mouse. Here I got as feedback about to work with the focus of the elements. So that the user could navigate through my robot with the keys of his keyboard such as tab and space. 

These I added. When the user is on an element it gets a light blue border and when the element is checked the border becomes dark blue. This way there is also a distinction in the active and non-active of an element.

| Focus Normal  | Focus Checked   |
|---|---|
|   <img src="https://github.com/davidsd29/Robo-Bolt-Head/blob/main/img/wiki/robot/build2/focus.PNG" alt="Focus state normal" width="200" height="200"/> |   <img src="https://github.com/davidsd29/Robo-Bolt-Head/blob/main/img/wiki/robot/build2/focus-checked.PNG" alt="Focus state button :checked" width="200" height="200"/> |


All of the animations you can find in the [animation file](https://github.com/davidsd29/Robo-Bolt-Head/wiki/animation).