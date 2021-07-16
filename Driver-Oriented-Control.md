# Why We Need Driver Oriented Control
//TODO WRITE THIS

# How to Code Driver-Oriented Control
We need to implement the `shift` method in MathUtils. It will return a `Point`, and take a `Point` and a `double shiftAngle` as parameters:
```Java
    public static Point shift(Point p, double shiftAngle){

    }
```
Next, we'll get the X and Y of the input `Point p` into a `rawX` and `rawY` variables:
```Java
    public static Point shift(Point p, double shiftAngle){
        double rawX = p.x;
        double rawY = p.y;
    }
```
Then, we'll implement the math equations we have. To do this, we'll need to use the method `Math.cos` and `Math.sin` to get cosine and sine, and we'll need to use `Math.toRadians` to convert our measurements, in degrees, to radians, which is what `Math.cos` and `Math.sin` are programmed to use. Here's the two equations we'll be implementing (you can view them better [here](https://www.desmos.com/calculator/ras3roch2y)):
* To shift X, with X as the unshifted X and Y as the unshifted Y, and A as the angle to shift: `x * cos(a) - y * sin(a)`
* To shift Y, with X as the unshifted X and Y as the unshifted Y, and A as the angle to shift: `x * sin(a) + y * cos(a)`
Let's take a look at what those equations will look like in out method, setting `x` to be the shifted `rawX` and `y` to be shifted `rawY`:
```Java
    public static Point shift(Point p, double shiftAngle){
        double rawX = p.x;
        double rawY = p.y;
        double x = (rawX * Math.cos(Math.toRadians(shiftAngle))) - (rawY * Math.sin(Math.toRadians(shiftAngle)));
        double y = (rawX * Math.sin(Math.toRadians(shiftAngle))) + (rawY * Math.cos(Math.toRadians(shiftAngle)));
    }
```
Finally, let's return those as a point:
```Java
    public static Point shift(Point p, double shiftAngle){
        double rawX = p.x;
        double rawY = p.y;
        double x = (rawX * Math.cos(Math.toRadians(shiftAngle))) - (rawY * Math.sin(Math.toRadians(shiftAngle)));
        double y = (rawX * Math.sin(Math.toRadians(shiftAngle))) + (rawY * Math.cos(Math.toRadians(shiftAngle)));
        return new Point(x, y);
    }
```
Congrats, you have a program that shifts things around the origin!
# Implementing Driver-Oriented Control
Now let's actually use this shift in our Tele-Op. Where our Tele-Op says:
```Java
        double drive = controller.rightStick().y;
        double strafe = controller.rightStick().x;
        double turn = controller.leftStick().x;
```
We're going to instead shift the `rightStick` points by the current angle, which we can find using `robot.imu.getAngle()`. This gives us a point back, so we can keep the same `.x` or `.y` syntax at the end.
```Java
        double drive = MathUtils.shift(controller.rightStick(), robot.imu.getAngle()).y;
        double strafe = MathUtils.shift(controller.rightStick(), robot.imu.getAngle()).x;
        double turn = controller.leftStick().x;
```
Now, each of our points will be shifted before being an input into `drive` and `strafe`! We've successfully coded Driver Oriented Control.