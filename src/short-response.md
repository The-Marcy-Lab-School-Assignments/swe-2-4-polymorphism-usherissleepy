# Short Responses

For this short response assignment, aim to write a response with the following qualities (your instructor will give you feedback on these areas):

- [] Addresses all parts of the prompt
- [] Accurately uses relevant technical terminology
- [] Is free of grammar and spelling mistakes (double check with grammarly!)
- [] Uses markdown to enhance readability (preview in VS Code with Command/Control + Shift + V)
- [] Is easy to comprehend

For each prompt below, write your response in the space provided. Aim to answer each prompt in 2-5 concise sentences. Make sure to preview your markdown to check how it is rendered before submitting.

## Prompt 1

Examine this code:

```js
class Shape {
  constructor(type) {
    this.type = type;
  }
  getArea() {
    return 0;
  }
}

class Circle extends Shape {
  constructor(radius) {
    super("circle");
    this.radius = radius;
  }
  getArea() {
    return Math.PI * this.radius ** 2;
  }
}

class Square extends Shape {
  constructor(side) {
    super("square");
    this.side = side;
  }
  getArea() {
    return this.side ** 2;
  }
}

const shapes = [new Circle(5), new Square(4), new Circle(3)];
const totalArea = shapes.reduce((sum, shape) => sum + shape.getArea(), 0);
```

Explain how this code demonstrates **polymorphism**. Why can we call `getArea()` on each shape without checking what type of shape it is?

## Response 1

This code illustrates **polymorphism** as we can consider all of the subclasses (`Circle` and `Square`) as Shape objects even if they each implement a different version of the `getArea()` function. Since there are both `Circle` and `Square` instances in the forms array, we may use `getArea()` on each one without first determining its type. Since JavaScript dynamically dispatches the appropriate function at runtime, each object is capable of executing its own `getArea()` method, because **polymorphism** enables us to create code that utilizes each subclass's unique behavior while working with a universal type (`Shape`), the reduce function is made clear and easy.

## Prompt 2

Look at this code:

```js
class Media {
  constructor(title) {
    this.title = title;
  }
  play() {
    return `Playing media: ${this.title}`;
  }
}

class Song extends Media {
  constructor(title, artist) {
    super(title);
    this.artist = artist;
  }
  play() {
    return `♪ Playing "${this.title}" by ${this.artist}`;
  }
}

class Podcast extends Media {
  constructor(title, host) {
    super(title);
    this.host = host;
  }
  play() {
    return `🎙️ Playing podcast "${this.title}" hosted by ${this.host}`;
  }
}

class Video extends Media {
  constructor(title, director) {
    super(title);
    this.director = director;
  }
  play() {
    return `🎬 Playing video "${this.title}" directed by ${this.director}`;
  }
}

const playlist = [
  new Song("Thriller", "Michael Jackson"),
  new Podcast("CodeNewbie", "Saron Yitbarek"),
  new Media("voice-memo.mp3"),
  new Video("Inception", "Christopher Nolan"),
];

playlist.forEach((item) => {
  console.log(item.play());
});
```

This code works, but it has some problems. Answer the following:

1. Rewrite the `Song` and `Podcast` classes to use inheritance and polymorphism. What changes would you make?
2. After your changes, rewrite the `playlist.forEach()` loop. How does polymorphism simplify this code?
3. Explain what would happen if you wanted to add a new `Video` class. Compare how much work it would take with the original code versus your improved version.

## Response 2

1. I made Song and Podcast extend the Media class and override the `play()` method so each subclass knows how to play itself. This removes the need for separate `playSong()` or `playPodcast()` methods.

2. Now we can just call item.play() on every object in the playlist, and each object automatically behaves correctly. There’s no need for instanceof checks or conditional logic.

3. With polymorphism, you just create a Video class that extends Media and overrides play(). In the original version, you would have to modify the loop with another if condition, but now no changes to the loop are needed.
