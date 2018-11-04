# Physics Helper in awesome-libgdx

Have you ever thought that every time you create a Box2D body, is a pain in the ass to create all those BodyDefs, and PolygonShapes, just to make a simple platform to test your character?

Cry no more! With the help of ```PhysHelp``` class, you can create Box2D body shapes and fixtures in only one line!

The most common shapes people need are Boxes and Circles, so i created some functions for it!

The default sintax for methods are:

```PhysHelp.create[BodyType][Shape][Body/Fixture](World world, [other arguments])```

Examples:

```PhysHelp.createDynamicBoxBody(World world, Vector2 position, Vector2 size)```

Creates a Dynamic box shaped body. Can also be used as:

```PhysHelp.createStaticBoxBody(World world, Vector2 position, Vector2 size)```

To create a Static body instead, or even only the fixture!

```PhysHelp.createBoxFixture(Body body, Vector2 relative, Vector2 size)```

To create circles is mainly the same thing:

```PhysHelp.createDynamicCircleBody(World world, Vector2 position, float radius)```

** All the units are passed in PIXEL units, awesome-libgdx already works on a scale of 45ppm, and it handles scaling by its own (most of the time) **

those create methods also can be called by passing the BodyType as an parameter instead of a specific function:

```PhysHelp.createCircleBody(World world, Vector2 position, float radius, BodyType type)```

RopeJoints are also easy to make!

```PhysHelp.ropeJoinBodies(Body bodyA, Body bodyB, float maxLength)```

This joins two bodies already created and set the rope length to ```maxLength```