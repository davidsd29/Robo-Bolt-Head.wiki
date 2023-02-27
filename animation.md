My robot has various animations controlled by the motherboard and buttons on the robot's chest.
# Chest animations
## Text Animation

The first animation controlled by the chest is the text animation. The robot responds when something is typed and if what is typed is similar to the pattern the input itself has.

Because we were not allowed to code with javascript during this course I added a nice addition to my animation.

| Normal  | Is typing   | Valid  |
|---|---|---|
|   <img src="https://github.com/davidsd29/Robo-Bolt-Head/blob/main/img/wiki/robot/build2/vault-closed.PNG" alt="Normale robot image" width="200" height="200"/>  | <img src="https://github.com/davidsd29/Robo-Bolt-Head/blob/main/img/wiki/robot/build2/typing.PNG" alt="Robot with normal electricity" width="200" height="200"/>  |   <img src="https://github.com/davidsd29/Robo-Bolt-Head/blob/main/img/wiki/robot/build2/javascript.PNG" alt="Robot with high electricity" width="200" height="200"/>  |

## Spark Animation
The second animation is arranged on the chest of the orbot. Here the user can control the electricity passing through the robot. The higher the brighter his spark will burn. At the highest value it even flickers because it gets an overload of electricity.

| Low  | Normal   | High  |
|---|---|---|
|   <img src="https://github.com/davidsd29/Robo-Bolt-Head/blob/main/img/wiki/robot/build2/animation1.png" alt="Robot with low electricity" width="200" height="200"/>  | <img src="https://github.com/davidsd29/Robo-Bolt-Head/blob/main/img/wiki/robot/build2/animation1.2.png" alt="Robot with normal electricity" width="200" height="200"/>  |   <img src="https://github.com/davidsd29/Robo-Bolt-Head/blob/main/img/wiki/robot/build2/animation1.3.png" alt="Robot with high electricity" width="200" height="200"/>  |


## Valut Animation

The last animation controlled from the chest is the vault animation. If this is checked then the door of the robot opens. This provides user access to the motherboard. Of course, the robot is not happy about this because it prefers that no one changes its settings.

| Vault Closed  | Valut Open  |
|---|---|
|   <img src="https://github.com/davidsd29/Robo-Bolt-Head/blob/main/img/wiki/robot/build2/vault-closed.PNG" alt="Robot valut closed" width="200" height="200"/> |   <img src="https://github.com/davidsd29/Robo-Bolt-Head/blob/main/img/wiki/robot/build2/vault-open.PNG" alt="Robot valut open" width="200" height="200"/> |


# Motherboard animations

## Bulk Animation
One of the animations is to make the robot bulk. In this process, the robot becomes muscular and also gets a bigger head

| Robot Normal Phase  | Robot Bulk Phase  |
|---|---|
|   <img src="https://github.com/davidsd29/Robo-Bolt-Head/blob/main/img/wiki/robot/build2/vault-closed.PNG" alt="Robot normal phase" width="200" height="200"/> |   <img src="https://github.com/davidsd29/Robo-Bolt-Head/blob/main/img/wiki/robot/build2/bulk.PNG" alt="Robot in bulk mode" width="200" height="200"/> |

## Darkmode Animation
The next animation controlled by the motherboard is darkmode. This allows you to put the robot but also the background in darkmode. The reason that I can put both into darkmode is because I use the same custom property for the background and the color of the robot.

| Robot Normal Phase  | Robot Darkmode  |
|---|---|
|   <img src="https://github.com/davidsd29/Robo-Bolt-Head/blob/main/img/wiki/robot/build2/vault-closed.PNG" alt="Robot normal phase" width="200" height="200"/> |   <img src="https://github.com/davidsd29/Robo-Bolt-Head/blob/main/img/wiki/robot/build2/darkmode.PNG" alt="Robot in darkmode" width="200" height="200"/> |

I wanted to adjust this by adjusting the value of the custom propety. The first way I did it unfortunately didn't work because I wanted to adjust the custom propety in the form but I don't define it in there. I had to adjust it in the :root because that is the html.

__Wrong code:__
``` css

form:has([name="darkmode"]:checked) {
    --body-gloss: #939393;
    --body-base: var(--secondary);
    --body-darkBase: var(--secondary);
}

```

__Right code:__
``` css

:root:has([name="darkmode"]:checked) {
    --body-gloss: #939393;
    --body-base: var(--secondary);
    --body-darkBase: var(--secondary);
}

```

## Demon mode

My robot does not adhere to the standard robot formats. Because with the demon mode, the robot turns into a robo-demon. In this, its antennas turn into wings, its ears become pointed and its iris red. To give even more of a demonic effect.

| Robot Normal Phase  | Robot Demon mode  |
|---|---|
|   <img src="https://github.com/davidsd29/Robo-Bolt-Head/blob/main/img/wiki/robot/build2/vault-closed.PNG" alt="Robot normal phase" width="200" height="200"/> |   <img src="https://github.com/davidsd29/Robo-Bolt-Head/blob/main/img/wiki/robot/build2/demon.PNG" alt="Robot in demon mode" width="200" height="200"/> |

## Error pahse

Unfortunately, not all functions are positive. One of the buttons on the motherboard causes error in the robot. In doing so, his arm falls off. And he is certainly not happy about that.

| Robot Normale Phase  | Robot Error  | Robot Error  |
|---|---|---|
|   <img src="https://github.com/davidsd29/Robo-Bolt-Head/blob/main/img/wiki/robot/build2/vault-closed.PNG" alt="Robot normal phase" width="200" height="200"/>  | <img src="https://github.com/davidsd29/Robo-Bolt-Head/blob/main/img/wiki/robot/build2/error1.PNG" alt="Robot error phase" width="200" height="200"/>  |   <img src="https://github.com/davidsd29/Robo-Bolt-Head/blob/main/img/wiki/robot/build2/error2.PNG" alt="Robot error" width="200" height="200"/>  |

### Ultimate demon
Because the buttons are checkboxes, the user has the ability to combine the animatyies. When this is done, the ultimate demon is created.

| Robot Normale Phase  | Robot Bluk  | Robot  Bulk + Dark  | Ultimate demon |
|---|---|---|---| 
|   <img src="https://github.com/davidsd29/Robo-Bolt-Head/blob/main/img/wiki/robot/build2/vault-closed.PNG" alt="Robot normal phase" width="200" height="200"/>  | <img src="https://github.com/davidsd29/Robo-Bolt-Head/blob/main/img/wiki/robot/build2/bulk.PNG" alt="Robot Bulk mode" width="200" height="200"/>  |   <img src="https://github.com/davidsd29/Robo-Bolt-Head/blob/main/img/wiki/robot/build2/dark-bulk.PNG" alt="Robot dark bulkmode" width="200" height="200"/>  |  <img src="https://github.com/davidsd29/Robo-Bolt-Head/blob/main/img/wiki/robot/build2/ultimate-demon.PNG" alt="Ulimate robot Demon" width="200" height="200"/>  |