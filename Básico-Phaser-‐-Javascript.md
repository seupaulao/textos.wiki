### index.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="author" content="Pello Xabier Altadill Izura">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Phaser Basic template</title>
<!--<script src="https://cdnjs.cloudflare.com/ajax/libs/phaser/3.86.0/phaser.min.js"></script>-->
<script src="phaser.min.js"></script>
</head>
<body>
<div id="container"></div>
<script src="./GameScene.js"></script>
<script src="./GameOver.js"></script>
<script src="./init.js"></script>
</body>
</html>
```

### init.js

```javascript
const config = {
width: 640,
height: 480,
parent: "container",
type: Phaser.CANVAS,
scene: [GameScene, GameOver]
};
new Phaser.Game(config);
``` 

### GameScene.js

```javascript
class GameScene extends Phaser.Scene {

	constructor () {
		super({ key: "GameScene"});
	}
	
	preload () {
		console.log("Preload");
	}
	
	create () {
		 console.log("Create");
		 
		 this.cameras.main.setBackgroundColor(0x00ff00);
		
		 this.add.text(320, 240, 'Faça algo legal!\n\nE compartilhe conosco:\nsupport@phaser.io', {
            		fontFamily: 'Arial Black', 
            		fontSize: 38, 
            		color: '#ffffff',
            		stroke: '#000000', 
            		strokeThickness: 8,
            		align: 'center'
       		 }).setOrigin(0.5);
       		 
       		 this.input.once('pointerdown', () => {
            		this.scene.start('GameOver');
        	 });
	}
	
	update (time, delta) {
		//console.log("Update", time, delta);
	}
}
```

### GameOver.js

```javascript
class GameOver extends Phaser.Scene {

	constructor () {
		super({ key: "GameOver"});
	}
	
	preload () {
		console.log("Preload");
	}
	
	create () {
		 console.log("Create");
		 
		 this.cameras.main.setBackgroundColor(0xff0000);
		
		 this.add.text(320, 240, 'GAME OVER', {
            		fontFamily: 'Arial Black', 
            		fontSize: 38, 
            		color: '#ffaaff',
            		stroke: '#000000', 
            		strokeThickness: 5,
            		align: 'center'
       		 }).setOrigin(0.5);
       		 
       		 this.input.once('pointerdown', () => {
            		this.scene.start('GameScene');
        	 });
	}
	
	update (time, delta) {
		//console.log("Update", time, delta);
	}
}
```